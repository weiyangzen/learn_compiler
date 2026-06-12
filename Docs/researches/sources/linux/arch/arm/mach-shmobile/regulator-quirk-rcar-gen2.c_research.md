# Research: sources/linux/arch/arm/mach-shmobile/regulator-quirk-rcar-gen2.c

## Purpose
This file implements a boot-time quirk for certain R-Car Gen2 boards where DA9063 and DA9210 regulators share a single IRQ line and can trigger an interrupt storm before both drivers are ready. The quirk detects the affected PMICs from DT and temporarily masks their internal interrupts over I2C.

## Important APIs/Data Structures
The main structure is `struct regulator_quirk`, which stores the PMIC match entry, DT node, parsed IRQ phandle arguments, an `i2c_msg` used to clear interrupt masks, and whether the IRQ line is shared. Important logic lives in `regulator_quirk_notify()` and the `arch_initcall` initializer `rcar_gen2_regulator_quirk()`.

## Control Flow
Init first checks whether the machine compatible is one of the affected boards, then scans matching PMIC nodes, records their I2C address and IRQ phandle, marks entries that share the same IRQ line, maps the IRQC monitor register, and installs a notifier on the I2C bus only if IRQ2 is asserted. When an I2C client device appears, the notifier sends masking writes to every PMIC on the same adapter that shares the IRQ, then removes the quirk once IRQ2 is no longer asserted.

## Dependencies
It depends on DT descriptions of the PMICs, the I2C bus notifier mechanism, DA9063 register definitions, direct access to the IRQC monitor register, and the assumption that all implicated PMICs are on the same I2C bus. It is also board-specific through compatible-string filtering.

## Integration Points
The file is selected in the Makefile for specific Gen2 SoCs and runs early enough to precede normal PMIC driver probing. It integrates platform IRQ-monitor state, DT PMIC metadata, and I2C core notifications to work around a hardware wiring issue.

## Risks
This is quirk code with strong assumptions: if the PMICs are not on the same I2C adapter, the masking strategy fails. The quirk also self-removes based on observed IRQ level, so incorrect polarity or monitor semantics could leave the interrupt storm unresolved.

## Test/Build Signals
Build signals include successful resolution of DA9063 register headers and I2C notifier APIs. Runtime confirmation is the absence of early shared-IRQ storms on the affected boards and logged messages showing the quirk masked PMIC interrupts when needed.
