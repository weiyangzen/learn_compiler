# Research: sources/linux/drivers/phy/qualcomm/Makefile

## Purpose
This file maps Qualcomm and Atheros PHY Kconfig symbols to compiled object files. It is the build glue that turns enabled PHY configuration options into driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_...) += ...` lines are kbuild assignments.
- Listed work-item mappings include `phy-ath79-usb.o`, `phy-qcom-apq8064-sata.o`, `phy-qcom-edp.o`, `phy-qcom-eusb2-repeater.o`, `phy-qcom-ipq4019-usb.o`, `phy-qcom-ipq806x-sata.o`, and `phy-qcom-ipq806x-usb.o`.
- Some symbols map to multiple objects, such as `PHY_QCOM_QMP_COMBO`.

## Control Flow
kbuild expands each `obj-$(CONFIG_SYMBOL)` based on whether the symbol is `y`, `m`, or unset. Enabled built-in symbols compile into the kernel image; module symbols compile as modules; unset symbols contribute no object.

## Dependencies
The Makefile depends on Kconfig deciding symbol values. It also assumes object basenames match source files in the same directory.

## Integration Points
Each source file in this Qualcomm subset is reachable from this Makefile through its Kconfig symbol. This file connects menu selection to actual driver compilation.

## Risks
A missing or misspelled object assignment silently prevents a configured driver from building. Multi-object assignments must remain aligned with source-level module boundaries.

## Test/Build Signals
The main signal is kbuild compiling the expected `.o` files when their `CONFIG_PHY_*` symbols are set. `make M=drivers/phy/qualcomm` or whole-kernel builds should show the selected objects.
