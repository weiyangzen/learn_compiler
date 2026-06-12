# Research: sources/linux/drivers/perf/arm_pmu_acpi.c

## Purpose
This file discovers and registers ARM CPU PMUs on ACPI systems. It converts MADT GICC performance-interrupt GSIs into Linux IRQs, associates CPUs with PMU instances by MIDR, handles ACPI CPU hotplug association, and creates platform devices for ACPI-described SPE and TRBE interrupts.

## Important APIs/Data Structures
The exported entry point is `arm_pmu_acpi_probe(armpmu_init_fn init_fn)`, used by the ARMv8 PMUv3 driver when ACPI is enabled. Per-CPU `probed_pmus` records the PMU associated with each CPU, and per-CPU `pmu_irqs` records the registered PMU IRQ. `arm_pmu_acpi_register_irq` and `arm_pmu_acpi_unregister_irq` manage MADT GICC performance interrupts. `arm_acpi_register_pmu_device` is a shared helper for creating homogeneous SPE/TRBE platform devices.

Local platform devices `spe_dev` and `trbe_dev` are conditionally compiled for `CONFIG_ARM_SPE_PMU` and `CONFIG_CORESIGHT_TRBE`. They each hold a single IRQ resource populated from the appropriate GICC interrupt field.

## Control Flow
`arm_pmu_acpi_probe` first parses PMU interrupts for all possible CPUs. For each CPU, `arm_pmu_acpi_register_irq` reads the MADT GICC performance interrupt, rejects GSI zero, derives edge/level trigger mode from GICC flags, registers the GSI, stores the IRQ in `pmu_irqs`, and immediately requests it through the common ARM PMU IRQ helper using `probed_pmus` as the per-CPU device cookie.

After IRQ parsing, a CPUHP state is installed so newly starting CPUs can be associated before common ARM PMU hotplug code runs. The probe then walks online CPUs. For each MIDR not already represented by a PMU, it allocates an `arm_pmu`, records the MIDR in `acpi_cpuid`, associates all currently online matching CPUs, calls the hardware driver's `init_fn`, assigns a unique `<base>_<idx>` PMU name, and registers the PMU.

Late CPU startup calls `arm_pmu_acpi_find_pmu`, matching the current CPU's MIDR against existing PMUs, then `arm_pmu_acpi_associate_pmu_cpu` records the PMU pointer, copies the CPU's IRQ into the PMU per-CPU event state if compatible, and adds the CPU to `supported_cpus`.

At subsystem init, if ACPI is active, the file also attempts to register SPE and TRBE platform devices. The helper requires a single IRQ resource and verifies all possible CPUs are homogeneous for heterogeneity ID and interrupt number before registering the device.

## Dependencies
The implementation depends on ACPI MADT GICC accessors, ACPI GSI registration, ACPI CPU topology heterogeneity IDs, ARM CPU MIDR data, CPU hotplug, common ARM PMU allocation/IRQ/register helpers, and platform-device registration. SPE and TRBE device creation depends on the GICC table length exposing the corresponding interrupt fields and the relevant config symbols.

## Integration Points
`arm_pmuv3.c` calls `arm_pmu_acpi_probe(armv8_pmuv3_pmu_init)` instead of registering the OF platform driver when ACPI is enabled. The common ARM PMU core later uses the per-CPU IRQs and `supported_cpus` populated here. The ACPI subsystem init hook creates `ARMV8_SPE_PDEV_NAME` and `ARMV8_TRBE_PDEV_NAME` devices so their independent drivers can bind without device-tree nodes.

## Risks
The implementation currently requires at least one CPU for each PMU type to be online at probe time, so fully late-discovered PMU types are not created. Error paths after `armpmu_alloc` or name allocation can leave earlier allocations from skipped `-ENODEV` cases to deviate from simple platform-device lifetime rules. IRQ compatibility must reject mismatched PPIs while allowing distinct SPIs. SPE/TRBE ACPI device creation requires homogeneous interrupt descriptions and rejects heterogeneous systems. GSI zero is treated as absent despite being technically valid by ACPI, matching practical QEMU behavior.

## Test/Build Signals
Build coverage requires ACPI ARM64 PMU support plus optional `CONFIG_ARM_SPE_PMU` and `CONFIG_CORESIGHT_TRBE`. Runtime signals include PMU registration with unique names per MIDR class, warnings for missing PMU IRQs, correct PPI/SPI handling, CPU hotplug association before common PMU startup, rejection of mismatched PPIs, successful SPE/TRBE platform-device registration on homogeneous MADT tables, and clean behavior when ACPI is disabled.
