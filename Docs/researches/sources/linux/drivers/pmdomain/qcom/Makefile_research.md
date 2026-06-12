# Research: sources/linux/drivers/pmdomain/qcom/Makefile

## Purpose
This Makefile maps Qualcomm PM-domain Kconfig symbols to their driver objects.

## Important APIs/Data Structures
The mappings are `CONFIG_QCOM_CPR -> cpr.o`, `CONFIG_QCOM_RPMPD -> rpmpd.o`, and `CONFIG_QCOM_RPMHPD -> rpmhpd.o`. There are no local data structures or compiler flag overrides.

## Control Flow
Kbuild expands each `obj-$(CONFIG_...)` assignment based on whether the symbol is disabled, built-in, or modular. The resulting objects are linked into the kernel or built as modules according to the tristate setting.

## Dependencies
Dependencies are enforced in `qcom/Kconfig`; this file assumes the symbols are valid. It depends on the corresponding source files existing in the same directory.

## Integration Points
This is the build connection between the Qualcomm PM-domain Kconfig menu and the CPR/RPM/RPMh driver implementations. It does not reference MediaTek or Marvell code.

## Risks
Object-name drift between Kconfig help, source filenames, and Makefile entries would silently break driver builds. Because this file is minimal, most functional risk lives in the source files it selects rather than here.

## Test/Build Signals
Verbose Kbuild output should show `cpr.o`, `rpmpd.o`, and `rpmhpd.o` included when their symbols are enabled. Module builds should produce the expected Qualcomm driver modules.
