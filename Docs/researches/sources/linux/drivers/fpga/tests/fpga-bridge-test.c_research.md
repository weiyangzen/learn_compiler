# Research: sources/linux/drivers/fpga/tests/fpga-bridge-test.c

## Purpose
This KUnit suite exercises the FPGA bridge core API with fake bridge devices. It verifies bridge lookup, exclusive acquisition, enable/disable callbacks, and list-based bridge management without depending on real FPGA hardware.

## Important APIs/Data Structures
`struct bridge_ctx` owns a KUnit device, registered `struct fpga_bridge`, and `struct bridge_stats`. `struct bridge_stats.enable` records the last requested bridge state. The fake `fpga_bridge_ops` implements only `enable_set`, which is enough to test state propagation through `fpga_bridge_disable()`, `fpga_bridge_enable()`, and bulk bridge helpers.

## Control Flow
`fpga_bridge_test_init()` registers one fake bridge before each test. `fpga_bridge_test_get()` checks `fpga_bridge_get()` returns the registered bridge and enforces `-EBUSY` on a second get. `fpga_bridge_test_toggle()` toggles the bridge and inspects the stats flag. `fpga_bridge_test_get_put_list()` registers a second bridge, gets both into a list, disables/enables the list, then puts the list and checks it is empty.

## Dependencies
The file depends on KUnit device helpers, `linux/fpga/fpga-bridge.h`, list handling in the bridge core, and module/KUnit test registration.

## Integration Points
The suite integrates with the kernel KUnit runner through `kunit_test_suite(fpga_bridge_suite)`. It targets the public FPGA bridge API used by FPGA regions and board-specific bridge drivers.

## Risks
The fake ops do not exercise hardware-specific timing, `enable_show`, deferred probe behavior, or error paths from failing bridge callbacks. The list test assumes callback ordering only through final state, not detailed sequencing.

## Test/Build Signals
Builds as a KUnit test module with suite name `fpga_bridge`. Successful signals are all KUnit expectations passing, especially exclusive bridge get behavior and list cleanup.
