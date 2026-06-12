# Research: sources/linux/include/linux/fpga/fpga-bridge.h

## Purpose
This header declares the generic FPGA bridge framework API. FPGA bridges control signal paths between processors, peripherals, and reconfigurable logic so they can be disabled during FPGA programming and re-enabled afterward.

## Important APIs/Data Structures
- `struct fpga_bridge_ops` provides low-level `enable_show`, `enable_set`, optional remove hook, and optional sysfs attribute groups.
- `struct fpga_bridge_info` packages registration parameters.
- `struct fpga_bridge` stores name, device, mutex, ops, owner module, image info pointer, list node, and private data.
- Get/put APIs retrieve bridges by device tree node or device.
- Single and list helpers enable, disable, release, and populate bridge lists.
- `fpga_bridge_register()` wraps `__fpga_bridge_register()` with `THIS_MODULE`; `fpga_bridge_unregister()` removes a bridge.

## Control Flow
A bridge provider registers bridge ops and private data. A region or programming flow gets one or more bridges, disables them before programming, loads the FPGA image through a manager, then re-enables and puts the bridges.

## Dependencies
The header depends on the device model and `fpga-mgr.h` for `struct fpga_image_info`.

## Integration Points
It is used by FPGA region code and low-level bridge drivers. Bridge lists are the integration mechanism between a region and the multiple bridges that protect or connect that region.

## Risks
Bridge enable/disable operations must be balanced and serialized through the framework mutex. Provider ops need correct module ownership so a module cannot disappear while a bridge is held. Failure during a multi-bridge sequence must unwind already changed bridges.

## Test/Build Signals
Build signals include provider and consumer drivers compiling with the registration macro. Runtime tests should exercise get/put reference handling, list enable/disable ordering, failure unwinds, remove hooks, and sysfs status through `enable_show`.
