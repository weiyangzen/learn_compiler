# Research: sources/linux/drivers/of/unittest.c

## Purpose
`unittest.c` is the OF subsystem's built-in runtime self-test suite. It injects testcase devicetree data, exercises OF lookup, property, phandle, address, IRQ, platform population, dynamic changeset, overlay, GPIO, I2C, lifecycle, and PCI dynamic-node behavior, and reports aggregate pass/fail counts.

## Important APIs/data structures
The local `struct unittest_results` plus the `unittest()` macro track pass/fail counts and print diagnostics. `EXPECT_BEGIN()`, `EXPECT_END()`, and related macros bracket log messages that are expected during negative tests.

Important local data structures include `struct node_hash` for duplicate phandle detection, `struct of_unittest_expected_res` and `struct of_unittest_expected_imap_item` for address/interrupt expected values, `struct unittest_gpio_dev`, `struct unittest_i2c_bus_data`, and `struct overlay_info`. Overlay tracking uses `track_ovcs_id[]`, `track_ovcs_id_overlay_nr[]`, and `track_ovcs_id_cnt`.

The file defines test platform, GPIO, I2C, I2C mux, PCI, and overlay notifier drivers/callbacks so the OF subsystem can be tested through real driver-core registration paths.

## Control flow
The suite entry point is `of_unittest()` registered with `late_initcall()`. It taints the kernel with `TAINT_TEST`, calls `unittest_data_add()` to unflatten and attach `testcases.dtbo`, ensures testcase data exists, runs many focused test functions, then prints final pass/fail totals.

`unittest_data_add()` copies linked testcase DTBO bytes, unflattens them, resolves phandles under the overlay mutex, and attaches testcase nodes to the live tree. Existing live nodes receive additional properties; detached nodes are spliced into the live tree and sysfs.

The base tests validate node path/alias lookup, dynamic property add/update/remove, tree linkage, printk formatting for `%pOF`, duplicate phandles, phandle-with-args parsing, mapped phandle args, property strings and copies, changesets, DMA ranges, PCI DMA ranges, bus ranges, `reg` parsing, address translation, interrupt parsing, IRQ refcounts, match tables, and platform population/depopulation.

Overlay tests are grouped under `CONFIG_OF_OVERLAY`. They use linked overlay blobs, apply overlays through `of_overlay_fdt_apply()`, track ids, assert platform or I2C device existence before and after apply/remove, test stacked removal ordering, validate notifier error propagation, exercise GPIO hog behavior, and run high-level overlay data cases including intentionally bad overlays.

PCI dynamic-node tests register a PCI driver for QEMU test devices, apply an overlay under the PCI device node, populate child platform devices, verify translated resources, and confirm cleanup after driver removal.

## Dependencies
The suite depends on many kernel subsystems: OF core, OF FDT unflattening, OF platform population, OF address/IRQ parsing, dynamic OF changesets, overlays, GPIO, I2C, I2C muxes, PCI, memblock/DMA helpers, and linked DTBO data from `unittest-data/Makefile`. Large portions are gated by configuration symbols such as `CONFIG_OF_OVERLAY`, `CONFIG_OF_GPIO`, built-in `CONFIG_I2C`, built-in `CONFIG_I2C_MUX`, and `CONFIG_PCI_DYNAMIC_OF_NODES`.

## Integration points
This file is the main runtime validation consumer for `overlay.c`, `resolver.c`, `platform.c`, and `property.c`. It consumes DTBO objects built by `unittest-data/Makefile`. Its fake platform/GPIO/I2C/PCI drivers test OF behavior through the driver core rather than through isolated helper calls only.

## Risks
Because this test mutates the live devicetree, it must carefully resolve phandles, attach nodes with locks, track overlay ids, and remove overlays in reverse order. Many negative tests expect specific log messages and error codes, so behavior changes can require synchronized test updates. Configuration gating means some test paths silently become stubs. The linked DTBO symbol tables and `struct overlay_info` table must stay aligned with build artifacts.

## Test/build signals
The primary runtime signal is the `### dt-test ### start/end of unittest` log with pass/fail counts. Expected error-message brackets distinguish intentional failures from regressions. Build signals come from successful linking of DTBO begin/end symbols and optional driver code. Useful targeted signals include successful `of_platform_populate()` create/destroy checks, overlay apply/remove pass logs, notifier error cases for overlays 16 through 20, and PCI child-count/resource checks when a compatible QEMU PCI test device is present.
