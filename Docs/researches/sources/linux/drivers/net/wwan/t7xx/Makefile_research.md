# Research: sources/linux/drivers/net/wwan/t7xx/Makefile

## Purpose
Defines the build composition for the MediaTek T7xx WWAN driver object. It aggregates PCIe, modem-state, CLDMA control-plane, DPMAIF data-plane, port, and netdev source files into the `mtk_t7xx` module when `CONFIG_MTK_T7XX` is enabled.

## Important APIs/Data Structures
The build target is `obj-${CONFIG_MTK_T7XX} := mtk_t7xx.o`. The `mtk_t7xx-y` object list includes core PCIe files, MHCCIF, state monitor, modem ops, CLDMA and HIF CLDMA, port proxy/control/WWAN, HIF DPMAIF TX/RX, DPMAIF hardware, and netdev support. `mtk_t7xx-$(CONFIG_WWAN_DEBUGFS)` conditionally adds `t7xx_port_trace.o`.

## Control Flow
Makefile control flow is Kbuild selection: enabling `CONFIG_MTK_T7XX` builds the aggregated module, while enabling `CONFIG_WWAN_DEBUGFS` adds trace-port support.

## Dependencies
Depends on Kbuild variables for `CONFIG_MTK_T7XX` and `CONFIG_WWAN_DEBUGFS`, and on the listed source files compiling as one module.

## Integration Points
Connects the T7xx driver directory to the broader WWAN build. It determines which implementation files participate in link-time symbol resolution for CLDMA, DPMAIF, port proxy, and netdev layers.

## Risks
Missing files in the object list cause unresolved symbols; extra files can pull in optional features unintentionally. Debugfs trace support is correctly conditional, so trace code must not be referenced unconditionally when `CONFIG_WWAN_DEBUGFS` is disabled.

## Test/Build Signals
Build tests should compile `CONFIG_MTK_T7XX=m/y` with and without `CONFIG_WWAN_DEBUGFS`. Link errors here are strong signals of API drift between T7xx submodules.
