# Research: sources/linux/drivers/fpga/tests/fpga-region-test.c

## Purpose
This KUnit suite validates FPGA region orchestration: finding a registered region, acquiring its bridges, disabling/enabling them around manager programming, and repeating programming cycles.

## Important APIs/Data Structures
`struct test_ctx` owns fake manager, bridge, region, devices, and stats. `mgr_stats.write_count` counts programming calls. `bridge_stats` records current enable state and counts transitions from disabled to enabled. `fake_region_get_bridges()` supplies the region bridge by calling `fpga_bridge_get_to_list()`.

## Control Flow
`fpga_region_test_init()` creates KUnit devices, registers a fake manager, fake bridge, and full FPGA region with `get_bridges`. `fpga_region_test_class_find()` uses `fpga_region_class_find()` with a parent-device matcher. `fpga_region_test_program_fpga()` allocates image info, programs the region, checks one manager write and one bridge activation, releases the bridge list, then repeats to verify reusable state.

## Dependencies
The file depends on KUnit, FPGA bridge/manager/region public APIs, KUnit action cleanup, and device class lookup behavior.

## Integration Points
The suite covers the coordination layer that connects FPGA region users to managers and bridges. It indirectly validates assumptions used by device-tree or platform FPGA region providers.

## Risks
The test uses one bridge and a manager with only `.write`, so it does not cover manager parse/init/complete paths, multi-bridge ordering, bridge callback failures, or region-specific hardware policy.

## Test/Build Signals
Builds as KUnit suite `fpga_region`. Passing output confirms region class lookup, bridge-list acquisition, region programming, bridge cycle accounting, and repeated programming after `fpga_bridges_put()`.
