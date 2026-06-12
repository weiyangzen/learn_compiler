# Research: sources/linux/drivers/thunderbolt/test.c

## Purpose

`test.c` is the Thunderbolt KUnit suite for path construction, tunnel allocation, credit allocation, DMA tunnel matching, and property directory parsing/formatting/copying. It builds synthetic `tb_switch` and `tb_port` topologies entirely in memory, then verifies that path and tunnel helpers choose the expected routes, lane adapters, HopIDs, tunnel layouts, and buffer credits.

## Important APIs/Data Structures

- KUnit entry points: `tb_test_cases[]`, `tb_test_suite`, and `kunit_test_suite(tb_test_suite)` register the `"thunderbolt"` test suite.
- Test topology builders: `alloc_switch()`, `alloc_host()`, `alloc_host_usb4()`, `alloc_host_br()`, `alloc_dev_default()`, `alloc_dev_with_dpin()`, `alloc_dev_without_dp()`, and `alloc_dev_usb4()` create mock routers and connect `remote`, `dual_link_port`, `bonded`, `total_credits`, `ctl_credits`, adapter type, route, generation, and credit allocation metadata.
- Resource helpers: `__ida_init()`, `__ida_destroy()`, and `kunit_ida_init()` attach `struct ida` lifecycle to the KUnit resource system for per-port HopID allocators.
- Expectation records: `struct port_expectation` validates path walking order; `struct hop_expectation` validates `struct tb_path_hop` input/output ports.
- Tunnel APIs under test include `tb_path_alloc()`, `tb_next_port_on_path()`, `tb_for_each_port_on_path`, `tb_tunnel_alloc_pci()`, `tb_tunnel_alloc_dp()`, `tb_tunnel_alloc_usb3()`, `tb_tunnel_alloc_dma()`, `tb_tunnel_put()`, `tb_tunnel_port_on_path()`, and `tb_tunnel_match_dma()`.
- Property APIs under test include `tb_property_parse_dir()`, `tb_property_find()`, `tb_property_format_dir()`, `tb_property_copy_dir()`, `tb_property_get_next()`, `tb_property_for_each`, and `tb_property_free_dir()`.

## Control Flow

The file first defines reusable mock hardware constructors. `alloc_switch()` initializes routes, port arrays, and HopID IDAs. `alloc_host()` and device variants populate Thunderbolt, PCIe, DisplayPort, NHI, and USB3 adapter types with realistic port numbers and credit settings. `alloc_dev_default()` optionally links a child switch to a parent by filling reciprocal `remote` pointers and, when requested, marks both lane pairs as bonded.

The path tests start with simple same-port and disconnected walks, then cover single-hop, daisy-chain, tree, complex tree, maximum-depth, unbonded lane 0/lane 1, chained lane 1, reverse lane 1, and mixed bonded/unbonded paths. They use direct iteration via `tb_next_port_on_path()` or `tb_for_each_port_on_path()` and compare every visited port against route/type/port expectations.

The tunnel allocation tests then verify PCIe, DisplayPort, USB3, and DMA tunnel constructors. Each test checks tunnel type, source/destination ports, number of paths, path lengths, edge hops, and direction-specific layout. DMA tests include full-duplex, RX-only, TX-only, multi-hop, and wildcard matching behavior.

The credit allocation tests build legacy and USB4 devices with different credit budgets and verify `initial_credits` and `nfc_credits` for PCIe, DisplayPort video/AUX, USB3, DMA, multiple DMA tunnels, and a combined all-client scenario. The last test group parses a static XDomain property block, checks named values/text/directories, formats it back to the same block, and verifies deep-copy equivalence.

## Dependencies

- Includes `<kunit/test.h>` and `<linux/idr.h>`.
- Includes local Thunderbolt headers `tb.h` and `tunnel.h`.
- Depends on structures, constants, and helpers from the Thunderbolt core: `struct tb_switch`, `struct tb_port`, `struct tb_path`, `struct tb_tunnel`, adapter type constants, route helpers, path iteration helpers, tunnel constructors, and property directory APIs.
- The file does not use real hardware I/O; it depends on mock in-memory switch/port state and KUnit allocation/resource cleanup.

## Integration Points

- Provides direct test coverage for `tunnel.c` path and tunnel allocation logic, especially the expected `tb_tunnel` path ordering and credit fields.
- Exercises path routing behavior from the Thunderbolt path layer through a variety of synthetic topologies, including disconnected, bonded, unbonded, and maximum-depth cases.
- Verifies property parsing APIs used by XDomain/device metadata handling, even though those functions live outside this file.
- The credit allocation fixtures encode assumptions about Intel USB4 hardware defaults; changes to `tunnel.c` credit policy should be reflected here.

## Risks

- The tests rely on manually constructed `tb_switch` and `tb_port` objects. If production code starts depending on fields not initialized here, tests may pass invalid assumptions or fail for reasons unrelated to the targeted behavior.
- Topology builders duplicate hardware layout knowledge. Port numbers, adapter capabilities, route encodings, and credit values must stay aligned with production expectations.
- Some helpers pass `NULL` as the `struct tb *` domain to tunnel/path constructors. This is useful for pure allocation tests but does not exercise domain eventing, locking, workqueues, or activation hardware paths.
- KUnit expectations cover many fixed credit values; legitimate policy changes in tunnel credit allocation can require widespread updates.

## Test/Build Signals

- The suite name is `"thunderbolt"` and can be selected through KUnit when the Thunderbolt test object is built.
- Strong positive signals are all KUnit cases in `tb_test_cases[]` passing, especially path walk, tunnel allocation, credit allocation, DMA match, and property parse/format/copy cases.
- Compile-time signals include successful resolution of KUnit, IDA, Thunderbolt path/tunnel/property symbols, and the static `root_directory[]` property block.
- Runtime failures usually point to changed routing semantics, HopID assignment, buffer-credit policy, or property block formatting.
