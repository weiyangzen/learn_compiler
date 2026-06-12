# Research: sources/linux/drivers/soc/qcom/Makefile

## Purpose
This Makefile maps Qualcomm SoC Kconfig symbols to implementation objects and composite modules.

## Important APIs/Data Structures
Direct mappings include `CONFIG_QCOM_COMMAND_DB` to `cmd-db.o`, `CONFIG_QCOM_APR` to `apr.o`, `CONFIG_QCOM_KRYO_L2_ACCESSORS` to `kryo-l2-accessors.o`, `CONFIG_QCOM_ICC_BWMON` to `icc-bwmon.o`, and `CONFIG_QCOM_INLINE_CRYPTO_ENGINE` to composite module `qcom_ice.o` containing `ice.o`. It also defines composite objects such as `qmi_helpers-y` and `qcom_rpmh-y`, plus local include CFLAGS for trace or internal headers.

## Control Flow
Kbuild evaluates each `obj-*` line from the active config and builds the corresponding object as built-in or module. Composite definitions group multiple implementation files behind one module name.

## Dependencies
Build dependencies come from the sibling Kconfig and the headers included by each object. The Makefile adds `-I$(src)` for files that include local trace/internal headers such as RPMH, AOSS, PMIC PD charger ULOG, and SMP2P.

## Integration Points
This file is the build integration point for Qualcomm SoC services consumed by audio, storage, interconnect, remoteproc, power, and platform drivers. The `qcom_ice-objs += ice.o` naming means the module object is `qcom_ice`, not simply `ice`.

## Risks
Composite module names must stay aligned with exported symbols and module autoload expectations. Adding a source file that needs local headers may require explicit CFLAGS like existing trace users. Multiple objects under one config, such as PMIC GLINK, are built together and cannot be selected independently here.

## Test/Build Signals
Targeted builds should check that enabling `QCOM_APR`, `QCOM_COMMAND_DB`, `QCOM_ICC_BWMON`, `QCOM_INLINE_CRYPTO_ENGINE`, and `QCOM_KRYO_L2_ACCESSORS` emits the expected objects/modules and resolves all local includes.
