Welcome to the nesfr7_simple_bringup wiki!

## `nesfr_system`
```
sudo cp nesfr_system /usr/local/bin
sudo mkdir -p /usr/local/share/nesfr_system/config
sudo cp config/main.config  /usr/local/share/nesfr_system/config/
```
```
/usr/local/bin/nesfr_system  --config /usr/local/share/nesfr_system/config/main.config
```
## launch
```
source /opt/ros/galactic/setup.bash
source /home/wom/ros_ws/install/setup.bash
ros2 launch nesfr7_simple_bringup nesfr7_simple.launch.py namespace:=nesfr7_01
```

## launch visuzliaion using rviz2
```
ros2 launch nesfr7_simple_bringup nesfr7_simple_rviz2.launch.py namespace:=nesfr7_01
```