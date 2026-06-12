# Research: sources/linux/drivers/firmware/qcom/Makefile

## Purpose
This Makefile maps Qualcomm firmware Kconfig symbols to kernel objects. It assembles the SCM driver from the common core plus modern and legacy call transports, and builds optional TZMem and QSEECOM drivers.

## Important APIs/Data Structures
The key build targets are `qcom-scm.o`, `qcom_tzmem.o`, `qcom_qseecom.o`, and `qcom_qseecom_uefisecapp.o`. `qcom-scm-objs` is composed from `qcom_scm.o`, `qcom_scm-smc.o`, and `qcom_scm-legacy.o`.

## Control Flow
Kbuild includes `qcom-scm.o` when `CONFIG_QCOM_SCM` is enabled. That composite object always contains the SCM core and both transport implementations, leaving runtime convention probing to choose the active path. TZMem and QSEECOM objects are added independently according to their configuration symbols.

## Dependencies
The Makefile depends on Kbuild object-list semantics and on `Kconfig` selecting prerequisite symbols. The composite SCM object depends on the internal header `qcom_scm.h` for shared descriptors and constants.

## Integration Points
This file is the build-time integration point between Kconfig and the implementation files in the Qualcomm firmware directory. It ensures `qcom_scm.c` can call both `scm_smc_call()` and `scm_legacy_call()` because those implementations are linked into the same module or built-in object.

## Risks
Because `qcom_scm-smc.o` and `qcom_scm-legacy.o` are always linked with SCM, compile errors in an unused runtime convention still break all SCM builds. The QSEECOM UEFI app driver is separate from the QSEECOM bus driver, so missing one symbol prevents full EFI-variable functionality.

## Test/Build Signals
Successful build should show `qcom-scm.o` containing three constituent objects. Enabling `CONFIG_QCOM_TZMEM`, `CONFIG_QCOM_QSEECOM`, or `CONFIG_QCOM_QSEECOM_UEFISECAPP` should add exactly the corresponding object files without changing the core SCM object list.
