# Research: sources/linux/drivers/net/ethernet/qualcomm/Makefile

## Purpose
This Makefile wires Qualcomm Ethernet driver objects and subdirectories into the kernel build. It maps Kconfig symbols to QCA7000 common, SPI, UART, EMAC, PPE, and RMNET build targets.

## Important APIs and Data Structures
- `obj-$(CONFIG_QCA7000) += qca_7k_common.o` builds common QCA7000 support.
- `obj-$(CONFIG_QCA7000_SPI) += qcaspi.o` with `qcaspi-objs := qca_7k.o qca_debug.o qca_spi.o` builds the SPI transport aggregate.
- `obj-$(CONFIG_QCA7000_UART) += qcauart.o` with `qcauart-objs := qca_uart.o` builds the UART transport aggregate.
- `obj-y += emac/` always descends into the EMAC subdirectory, where `CONFIG_QCOM_EMAC` decides whether the EMAC module is built.
- `obj-$(CONFIG_QCOM_PPE) += ppe/` and `obj-$(CONFIG_RMNET) += rmnet/` wire optional subdirectories.

## Control Flow
The kbuild system evaluates each `obj-*` line after Kconfig selection. The EMAC directory is always visited, but its own Makefile controls whether any object is emitted. PPE and RMNET subdirectories are visited only when their symbols are enabled.

## Dependencies
This file depends on symbol definitions from the Qualcomm Kconfig file and on the presence of the listed source files or child Makefiles in the Qualcomm Ethernet tree.

## Integration Points
The top-level networking build includes this Makefile when Qualcomm Ethernet drivers are in scope. It delegates EMAC details to `sources/linux/drivers/net/ethernet/qualcomm/emac/Makefile` and uses aggregate object naming for QCA7000 transports.

## Risks
Because `emac/` is under `obj-y`, syntax errors in the EMAC Makefile can affect builds even when `CONFIG_QCOM_EMAC` is disabled. Aggregate object lists must stay synchronized with source filenames; missing or renamed QCA files would break module builds.

## Test and Build Signals
Targeted builds should show `qca_7k_common.o`, `qcaspi.o`, `qcauart.o`, `emac/`, `ppe/`, and `rmnet/` included according to their Kconfig symbols. A disabled `CONFIG_QCOM_EMAC` should still traverse `emac/` without producing `qcom-emac.o`.
