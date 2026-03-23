# 5010Asignment7

```
let img;
let data;
let myShader;
let pg; 

function preload(){
  img = loadImage('111.png');
  data = loadJSON('https://api.worldbank.org/v2/countries/CHN/indicators/SP.POP.TOTL?per_page=5000&format=json');

  myShader = loadShader('shader.vert', 'shader.frag');
}

function setup() {
  createCanvas(600, 600, WEBGL);
  noStroke();

  pg = createGraphics(600, 600);
  pg.colorMode(HSB);
}

function draw(){
  if(!data) return;


  pg.background(255,180,0);

  let records = data[1];

  for(let i = 0; i < records.length; i++){
    let x = records[i].value / 2000000;

    pg.fill(random(255), 200, 200);
    pg.noStroke();
    pg.circle(300, 300, x);
  }

  pg.image(img, -20, -20, 640, 640);


  shader(myShader);

  myShader.setUniform('u_texture', pg);
  myShader.setUniform('u_time', millis() / 1000.0);

  rect(-width/2, -height/2, width, height);
}
```
## shader.frag:
```
#ifdef GL_ES
precision mediump float;
#endif

uniform sampler2D u_texture;
uniform float u_time;
varying vec2 vTexCoord;

void main() {
    vec2 uv = vTexCoord;

  
    uv.y += sin(uv.x * 10.0 + u_time) * 0.02;

    vec4 color = texture2D(u_texture, uv);

  
    color.r += sin(u_time) * 0.1;

    gl_FragColor = color;
}
```
## shader.vert:
```
attribute vec3 aPosition;
attribute vec2 aTexCoord;

varying vec2 vTexCoord;

void main() {
  vTexCoord = aTexCoord;
  vec4 positionVec4 = vec4(aPosition, 1.0);
  gl_Position = positionVec4;
}
```
