# Research: sources/linux/drivers/media/dvb-frontends/Makefile

## Purpose
This Makefile maps DVB frontend Kconfig symbols to kernel objects and composite object groups. It is the build glue for the many demodulator, tuner, LNB/SEC, and analog companion drivers in this directory.

## Important APIs/data structures
- `ccflags-y += -I$(srctree)/drivers/media/tuners/` exposes tuner headers to all frontend builds.
- `cxd2820r-objs`, `drxd-objs`, `drxk-objs`, `stb0899-objs`, and `stv0900-objs` define multi-object modules.
- Requested mappings include `obj-$(CONFIG_DVB_A8293) += a8293.o`, `obj-$(CONFIG_DVB_AF9013) += af9013.o`, `obj-$(CONFIG_DVB_AF9033) += af9033.o`, `obj-$(CONFIG_DVB_AS102_FE) += as102_fe.o`, `obj-$(CONFIG_DVB_ASCOT2E) += ascot2e.o`, `obj-$(CONFIG_DVB_ATBM8830) += atbm8830.o`, and the AU8522 common/digital/V4L split.

## Control flow
Kbuild expands each `obj-$(CONFIG_...)` line according to whether the symbol is built-in, modular, or disabled. Composite modules are assembled from their `*-objs` lists. A conditional adds the USB DVB include path when the RTL2832 SDR option is enabled.

## Dependencies
The Makefile depends on symbols declared in the sibling Kconfig and on Kbuild conventions for object aggregation. Several built objects also rely on headers from `drivers/media/tuners`, and the RTL2832 SDR path additionally relies on USB DVB include files when enabled.

## Integration points
Each driver implementation file in this work item is reached through this file when its Kconfig symbol is enabled. AU8522 is intentionally split so `au8522_common.o` is selected by the hidden base symbol, `au8522_dig.o` by DTV support, and `au8522_decoder.o` by V4L analog support.

## Risks
The comment asks maintainers to keep entries alphabetically sorted by Kconfig name; misplaced entries can cause review churn and make symbol/object auditing harder. Common-object splits can break linkage if a visible option stops selecting its shared base symbol. Include-path changes are global to the directory and can mask missing local includes.

## Test/build signals
Build signals are generated `.o` or `.ko` files for the enabled `CONFIG_DVB_*` symbols and successful linkage of composite modules. A focused check is enabling each requested symbol as `m` and confirming the expected module object appears without unresolved references.
