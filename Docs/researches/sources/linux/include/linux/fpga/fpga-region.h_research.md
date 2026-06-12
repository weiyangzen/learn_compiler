# Research: sources/linux/include/linux/fpga/fpga-region.h

## Purpose
This header declares the FPGA region framework, which coordinates a manager, compatibility data, image info, and bridge list to program a specific reconfigurable region.

## Important APIs/Data Structures
- `struct fpga_region_info` provides the manager, optional compatibility id, private data, and optional `get_bridges()` callback.
- `struct fpga_region` stores device, mutex, bridge list, manager pointer, active image info, compat id, owner module, private data, and bridge-discovery callback.
- `fpga_region_class_find()` searches registered regions.
- `fpga_region_program_fpga()` executes region programming.
- Registration macros wrap full and simple registration with `THIS_MODULE`; `fpga_region_unregister()` removes a region.

## Control Flow
A provider registers a region tied to an FPGA manager and optional bridge lookup. A consumer attaches `fpga_image_info` to the region, the region gathers bridges, disables them, invokes the manager load path, and re-enables/puts bridges as programming completes or unwinds.

## Dependencies
The header depends on the device model, FPGA manager, and FPGA bridge APIs.

## Integration Points
Regions are the orchestration layer above managers and bridges. Device-tree overlays or platform drivers typically identify which manager and bridge set belongs to a region.

## Risks
Programming must serialize through the region mutex. `get_bridges()` must populate `bridge_list` correctly and release entries on errors. Compatibility ids must match the target region. Misordered bridge handling can expose partially configured logic to live buses.

## Test/Build Signals
Build providers should exercise both registration paths. Runtime signals include successful class lookup, bridge discovery, manager load invocation, error unwinds, region mutex serialization, and unregister cleanup.
