# Research: sources/linux/drivers/interconnect/qcom/Kconfig

## Purpose
This Kconfig file defines the build matrix for Qualcomm interconnect drivers, including RPMH-based NoC providers, SMD RPM providers, BCM voter support, and individual SoC descriptor drivers.

## Important APIs/Data Structures
Important symbols in this subset are `INTERCONNECT_QCOM`, `INTERCONNECT_QCOM_BCM_VOTER`, `INTERCONNECT_QCOM_ELIZA`, `INTERCONNECT_QCOM_GLYMUR`, `INTERCONNECT_QCOM_RPMH_POSSIBLE`, `INTERCONNECT_QCOM_RPMH`, and `INTERCONNECT_QCOM_SMD_RPM`. Many additional SoC symbols follow the same dependency pattern.

## Control Flow
Base Qualcomm support depends on `ARCH_QCOM`. RPMH SoC drivers depend on `INTERCONNECT_QCOM_RPMH_POSSIBLE` and select `INTERCONNECT_QCOM_RPMH` plus `INTERCONNECT_QCOM_BCM_VOTER`. Older SMD RPM drivers depend on `INTERCONNECT_QCOM`, `QCOM_SMD_RPM`, and select `INTERCONNECT_QCOM_SMD_RPM`.

## Dependencies
RPMH support is constrained by `QCOM_RPMH`, `QCOM_COMMAND_DB`, and `OF`, with special compile-test handling to avoid link failures when dependencies are modules. SMD RPM support depends on `QCOM_SMD_RPM`.

## Integration Points
The symbols map to object rules in `qcom/Makefile`. `eliza.c` and `glymur.c` use the RPMH path and BCM voter, while `icc-rpm.c`/`icc-rpm-clocks.c` are part of the SMD RPM object.

## Risks
The file is broad and easy to desynchronize from Makefile object rules. Some help text contains typos or inconsistent capitalization, but the main technical risk is dependency mismatch causing link failures for built-in versus modular RPMH/command-db combinations.

## Test/Build Signals
Build matrix testing should cover RPMH compile-test, real ARCH_QCOM RPMH, and SMD RPM configurations. Enabling `INTERCONNECT_QCOM_ELIZA` or `INTERCONNECT_QCOM_GLYMUR` should select the BCM voter and RPMH helper objects.
