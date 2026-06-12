# Research: sources/linux/drivers/ntb/test/Makefile

## Purpose
This Makefile connects NTB test Kconfig symbols to their object files. It is the build glue for the NTB pingpong, debug tool, performance, and MSI test clients.

## Important APIs/data structures
The file uses standard kernel `obj-$(CONFIG_...) += ...` assignments. The object mappings are `CONFIG_NTB_PINGPONG` to `ntb_pingpong.o`, `CONFIG_NTB_TOOL` to `ntb_tool.o`, `CONFIG_NTB_PERF` to `ntb_perf.o`, and `CONFIG_NTB_MSI_TEST` to `ntb_msi_test.o`.

## Control flow
There is no runtime control flow. During kbuild evaluation, each selected config symbol contributes the corresponding object to the directory build. If a symbol is m, the object is built as a module; if y, it is linked built-in according to the surrounding kernel build.

## Dependencies
The Makefile depends on the Kconfig symbols declared in `sources/linux/drivers/ntb/test/Kconfig` and on the matching C source files in the same directory. It also depends on the parent NTB build system descending into this test directory.

## Integration points
This file is the direct integration point between configuration and compilation for the test clients. The resulting objects register NTB clients at module init and expose debugfs-based test interfaces.

## Risks
The file is intentionally simple; the main risk is symbol/source drift. If a source file is renamed or a Kconfig symbol changes without updating this Makefile, the selected test will not build.

## Test/build signals
Kernel build output should include the matching object or module whenever the corresponding `CONFIG_NTB_*` test symbol is enabled. A clean `make M=drivers/ntb/test` equivalent in this source layout would validate these mappings.
