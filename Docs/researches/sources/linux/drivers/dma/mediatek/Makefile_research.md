# Research: sources/linux/drivers/dma/mediatek/Makefile

## Purpose
This Makefile maps the MediaTek DMA Kconfig symbols to the driver objects built in this directory.

## Important APIs/data structures
- `obj-$(CONFIG_MTK_UART_APDMA) += mtk-uart-apdma.o`
- `obj-$(CONFIG_MTK_HSDMA) += mtk-hsdma.o`
- `obj-$(CONFIG_MTK_CQDMA) += mtk-cqdma.o`
- The object list is the primary build integration interface.

## Control flow
- During kernel build evaluation, each `obj-$(CONFIG_...)` line conditionally appends the corresponding object to the directory build.
- There is no aggregation or shared library object here; each driver compiles independently when its config symbol is enabled.

## Dependencies
- Depends directly on the config symbols declared in `mediatek/Kconfig`.
- Indirectly depends on the source files named by the object list and on shared headers such as `../virt-dma.h`.

## Integration points
- Bridges Kconfig decisions to actual compilation.
- Preserves a one-to-one mapping between feature flags and implementation files, which simplifies subsystem-level bisects and compile troubleshooting.

## Risks
- There is no shared helper object in this directory, so any cross-driver commonality must stay duplicated or come from external headers/helpers; refactors that add local common code would require Makefile changes.
- Misalignment between Kconfig symbol names and these object mappings would silently drop driver builds, so this file is a critical but minimal integration point.

## Test/build signals
- Successful compilation of enabled MediaTek DMA drivers depends on these lines being active.
- Because the file is minimal and declarative, build failures here usually indicate symbol renames or missing source files rather than logic issues.
