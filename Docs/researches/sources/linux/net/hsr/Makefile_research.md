# Research: sources/linux/net/hsr/Makefile

## Purpose
Defines Kbuild composition for the HSR/PRP driver and optional PRP duplicate discard tests.

## Important APIs/Data Structures
- `obj-$(CONFIG_HSR) += hsr.o` builds the driver when selected.
- `hsr-y` links `hsr_main.o`, `hsr_framereg.o`, `hsr_device.o`, `hsr_netlink.o`, `hsr_slave.o`, and `hsr_forward.o`.
- `hsr-$(CONFIG_DEBUG_FS) += hsr_debugfs.o` conditionally adds debugfs support.
- `obj-$(CONFIG_PRP_DUP_DISCARD_KUNIT_TEST) += prp_dup_discard_test.o` gates tests.

## Control Flow
The Makefile has no runtime behavior. Build flow composes core event handling, frame registry, device ops, netlink, slave handling, forwarding, and optional debugfs into `hsr.o`.

## Dependencies
- `CONFIG_HSR`, `CONFIG_DEBUG_FS`, and `CONFIG_PRP_DUP_DISCARD_KUNIT_TEST`.
- Several referenced source files are outside this work item; they are build dependencies but not researched here.

## Integration Points
- Connects Kconfig selection to actual object linkage.
- Debugfs support in `hsr_debugfs.c` is compiled only when `CONFIG_DEBUG_FS` is enabled.

## Risks
- Missing a source in `hsr-y` would produce unresolved symbols or missing runtime hooks.
- Reports for this work item cover only listed HSR files, so `hsr_netlink.c` and `hsr_slave.c` are dependencies but not analyzed here.

## Test/Build Signals
- Successful `CONFIG_HSR` build links `hsr.o`.
- Optional KUnit object builds when the test config is enabled.
