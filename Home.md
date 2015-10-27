# centroid - first steps

## Server

### Handler 
* has access to "dummy-DB"

### Communication Google

1. setup for google-api requests
2. send google-api requests: route between two points
3. get multiple routes to centroid 
4. for multiple points (depending on custom choosing)

### Communication device

1. receive REST put...
2. receive GPS position from device

### Route Logic

1. calculate centroid from polynom of GPS-coordinates
2. get default route (walk) to centroid for all points
3. get custom  routes (walk/car/bike/train) to centroid for all points
4. get good centroids (transportation types: with/without)
  * -> with: clustering algorithm with edge weights  

* static weight (transportation mode) and dynamic weight from algorithm (centroid)
* validate centroid
* categorise routes 
* calculate optimal centroid (weight: Cafe,Bar availability)

## Device
* Support till 4.1 (Jelly Bean)

1. get position (GPS)
2. setup simple UI
  * View Go Button --> show position on map
3. send position to server
4. Receive centroid from server --> show centroid on map
5. get route (transportation mode) --> show route to centroid on map
6. choose transportation
7. join centroid request
8. friend connection
  1. access contacts --> generate centroid-friendslist
  2. choose from from centroid friends to request centroid

## Ideas

* ** clustering graph
* ** check traffic
* *** always check if bike is also possible (health :)) after centroid is decided
* *** pickup functionality

