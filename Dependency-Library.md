|library name|Library version|license|
|---|---|---|
|STL|20(gcc-14)|GPLv3|
|glog|v0.7.0|BSD-3-Clause lisense|
|libczmq|v4.2.1|MPL-2.0 lisense|
|libzmq|v4.3.4|MPL-2.0 lisense|
|nlohmann::json|v3.11.3|MIT lisense|
|hiredis|1.2.0|BSD-3-Clause license|


Dependent on the modern C++ library (gcc-14) for main development, it uses object-oriented thinking to further encapsulate the high-level API-czmq of zmq, which facilitates the development and use of zio. 

It uses nlohmannJson, which only contains header files, to minimize dependencies as much as possible. glog is a dependency-free logging library with relatively comprehensive functions and an active community, making it easy to use, so it is used as the log output library.

A set of Redis clients has been encapsulated based on hiredis.