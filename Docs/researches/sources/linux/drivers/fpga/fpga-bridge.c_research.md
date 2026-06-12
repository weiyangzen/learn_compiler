# Research: sources/linux/drivers/fpga/fpga-bridge.c

## Purpose
This file implements the FPGA bridge framework class. Bridges represent controllable datapaths between a CPU/SoC fabric and FPGA logic; the framework lets region programming disable bridges before loading an image and re-enable them afterward.

## Important APIs/Data Structures
The main object is `struct fpga_bridge` from the public FPGA bridge header. This file maintains an IDA for `brN` devices and exposes `fpga_bridge_enable()`, `fpga_bridge_disable()`, `fpga_bridge_get()/put()`, OF lookup, list helpers for multiple bridges, and `__fpga_bridge_register()/fpga_bridge_unregister()`. Sysfs attributes expose `name` and `state`.

## Control Flow
Registration validates ops/name, allocates an ID, initializes the bridge mutex/list node, registers a class device, and populates OF children under the bridge. Get paths find a bridge by OF node or parent device, take an exclusive mutex with `mutex_trylock()`, and pin the ops owner module. List helpers get bridges, add them to a protected list, enable/disable them in list order, and put/remove them when done.

## Dependencies
The file depends on the Linux device class model, OF platform population, IDA allocation, spinlocks for list updates, and bridge-specific low-level ops supplied by hardware drivers.

## Integration Points
`fpga-region.c` calls `fpga_bridges_disable()` before `fpga_mgr_load()` and `fpga_bridges_enable()` after successful programming. `of-fpga-region.c` discovers bridges from parent nodes or `fpga-bridges` properties and uses `of_fpga_bridge_get_to_list()`.

## Risks
Bridge get is exclusive and can fail with `-EBUSY`, so overlay/programming workflows depend on correct put paths. Low-level bridge drivers may omit `enable_show`, causing state to default to enabled. If enabling a later bridge fails, earlier bridges remain in their current state; callers must decide recovery behavior.

## Test/Build Signals
Build signals include the `fpga_bridge` class and exported symbols. Runtime signals include `/sys/class/fpga_bridge/br*/name`, `/state`, successful bridge acquisition during region programming, and KUnit bridge tests from this subtree when enabled.
