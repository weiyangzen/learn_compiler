# Research: sources/linux/drivers/fpga/fpga-region.c

## Purpose
This file implements the FPGA region framework class. A region groups an FPGA manager, optional bridges, compatibility metadata, and image information into the unit that gets programmed.

## Important APIs/Data Structures
Exports include `fpga_region_class_find()`, `fpga_region_program_fpga()`, `__fpga_region_register_full()`, `__fpga_region_register()`, and `fpga_region_unregister()`. `struct fpga_region` owns the manager pointer, bridge list, optional `get_bridges` callback, image info, compat id, mutex, module owner, private data, and class device.

## Control Flow
Registration allocates a region ID, initializes the mutex and bridge list, attaches manager/compat/get-bridges fields, and registers a `regionN` class device. Programming gets an exclusive region reference, locks the manager, optionally obtains bridges, disables bridges, calls `fpga_mgr_load()`, re-enables bridges, then unlocks and releases the region. Error paths release bridges only when they were dynamically acquired.

## Dependencies
The region framework depends on the FPGA manager and bridge frameworks, device class infrastructure, IDA allocation, module owner references, and `struct fpga_image_info` prepared by callers.

## Integration Points
`of-fpga-region.c` registers OF-backed regions and supplies `of_fpga_region_get_bridges()`. DFL core registers a base FPGA region for enumerated DFL containers. Region programming is the central join point between overlay parsing, bridge gating, and manager loading.

## Risks
Successful programming with dynamic bridge acquisition intentionally leaves bridge references held until overlay removal, preventing unsafe reprogramming; callers must put bridges at the right lifecycle point. If bridge enable fails after a successful load, the FPGA may be programmed but inaccessible. Region mutex and manager mutex ordering must remain consistent.

## Test/Build Signals
Build signals include class registration as `fpga_region`. Runtime signals include `regionN` class devices, optional `compat_id`, successful bridge disable/load/enable sequences, and KUnit region tests.
