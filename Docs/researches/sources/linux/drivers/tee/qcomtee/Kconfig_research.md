# Research: sources/linux/drivers/tee/qcomtee/Kconfig

## Purpose
`qcomtee/Kconfig` exposes the Qualcomm Trusted Execution Environment driver option. It controls building QCOMTEE support for Qualcomm platforms and compile-test configurations.

## Important APIs/Data Structures
The single symbol is `QCOMTEE`, a tristate depending on `ARCH_QCOM || COMPILE_TEST` and little-endian CPUs. It selects `QCOM_SCM` and `QCOM_TZMEM_MODE_SHMBRIDGE`.

## Control Flow
There is no runtime flow. Kconfig selection decides whether the qcomtee Makefile builds the combined `qcomtee.o` object and ensures required Qualcomm SCM/trustzone memory support is selected.

## Dependencies
It depends on Qualcomm architecture support or compile testing, non-big-endian CPUs, Qualcomm SCM, and the selected TZ memory bridge mode.

## Integration Points
The symbol feeds `drivers/tee/qcomtee/Makefile` and makes the QTEE driver available to the TEE subsystem and Qualcomm secure monitor stack.

## Risks
The explicit `!CPU_BIG_ENDIAN` dependency suggests protocol or object layout assumptions. Missing selected dependencies would break calls into Qualcomm firmware or shared-memory bridge setup.

## Test/Build Signals
Signals include Kconfig visibility on Qualcomm or compile-test builds, `CONFIG_QCOMTEE` causing `qcomtee.o` to build, and selected SCM/TZMEM symbols appearing in resolved configs.
