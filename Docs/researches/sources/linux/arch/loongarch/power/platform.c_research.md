# Research: sources/linux/arch/loongarch/power/platform.c

## Purpose
This file provides LoongArch platform power-management glue: ACPI wake enablement, cpufreq device registration, and discovery of the suspend entry point used for ACPI S3 on Loongson systems.

## Important APIs/data structures
- `enable_gpe_wakeup()`.
- `enable_pci_wakeup()`.
- Static platform device `loongson3_cpufreq_device`.
- Init hooks `loongson_cpufreq_init()` and `loongson3_acpi_suspend_init()`.
- `default_suspend_addr()`.

## Control flow
- Wake helpers return immediately if ACPI is disabled or reduced-hardware mode is active; otherwise they enable all wake GPEs or PCIe wake signaling bits.
- `loongson_cpufreq_init()` registers a cpufreq platform device only if `cpu_has_scalefreq` is true.
- `loongson3_acpi_suspend_init()` enables SCI if needed, checks S3 support, evaluates the optional `\\SADR` ACPI method, and stores either a hardware-provided suspend routine or a default ACPI `acpi_enter_sleep_state(ACPI_STATE_S3)` wrapper into `loongson_sysconf.suspend_addr`.

## Dependencies
- ACPI core and bit-register helpers.
- LoongArch/Loongson platform state in `loongson_sysconf`.
- Platform-device core for cpufreq registration.

## Integration points
- Suspend code in `suspend.c` uses `enable_gpe_wakeup()`, `enable_pci_wakeup()`, and `loongson_sysconf.suspend_addr`.
- Cpufreq support depends on the platform device registered here.

## Risks
- Suspend entry discovery depends on firmware ACPI behavior and the optional `\\SADR` extension.
- Wake register programming is skipped entirely in reduced-hardware mode, so correctness relies on firmware expectations there.

## Test/build signals
- Build signals: `arch_initcall` for cpufreq device registration and `device_initcall` for ACPI suspend init.
- Runtime signals: informational logs indicating whether default ACPI S3 or the Loongson `SADR` extension is used.
