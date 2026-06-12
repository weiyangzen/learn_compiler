# Research: sources/linux/drivers/firmware/samsung/Kconfig

## Purpose
This Kconfig file defines the Samsung Exynos ACPM protocol driver option. The option enables a mailbox-backed protocol layer for communication between the application processor and Alive Clock and Power Manager firmware.

## Important APIs/Data Structures
The only symbol is `EXYNOS_ACPM_PROTOCOL`, a tristate depending on `ARCH_EXYNOS || COMPILE_TEST` and `MAILBOX`. It describes an interface used by client drivers for services offered by the APM module, including clocks/DVFS and PMIC access in the implementation files.

## Control Flow
Kconfig presents `EXYNOS_ACPM_PROTOCOL` as a buildable driver when the architecture or compile-test dependency and mailbox dependency are met. The symbol directly controls the `acpm-protocol.o` composite object in the Samsung firmware Makefile.

## Dependencies
The option depends on Exynos platform support or compile testing and the mailbox subsystem. Runtime support also needs compatible device tree nodes, shared SRAM, and the Exynos mailbox controller.

## Integration Points
When enabled, the implementation exports `devm_acpm_get_by_node()` and ACPM operation tables that client drivers can use for DVFS and PMIC operations. It also creates an ACPM clock platform device for supported SoCs.

## Risks
Enabling under `COMPILE_TEST` gives syntax/API coverage but not firmware behavioral coverage. The protocol is SoC-specific and currently tied to match data such as the GS101 init-data offset. Missing mailbox or shared-memory DT properties will defer or fail probe.

## Test/Build Signals
Build signal is inclusion of `acpm-protocol.o`. Runtime signals include successful `exynos-acpm-protocol` probe, channel discovery from shared memory, mailbox channel acquisition, child platform population, and successful ACPM client transfers.
