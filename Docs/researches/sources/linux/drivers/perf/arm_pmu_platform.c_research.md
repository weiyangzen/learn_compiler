# Research: sources/linux/drivers/perf/arm_pmu_platform.c

## Purpose
This file provides device-tree and legacy platform probing for ARM CPU PMU devices. It allocates the common ARM PMU object, parses IRQ resources and CPU affinity, selects the correct hardware init function from OF match data or a CPUID probe table, requests PMU interrupts, and registers the PMU with perf.

## Important APIs/Data Structures
The exported entry point is `arm_pmu_device_probe(struct platform_device *pdev, const struct of_device_id *of_table, const struct pmu_probe_info *probe_table)`. It is used by ARMv6, ARMv7, ARMv8 PMUv3, and XScale platform drivers.

Important helpers are `pmu_parse_irqs`, `pmu_parse_percpu_irq`, `pmu_parse_irq_affinity`, `armpmu_request_irqs`, `armpmu_free_irqs`, and `probe_current_pmu`. The code fills fields in `struct arm_pmu`, especially `plat_device`, `pmu.parent`, `supported_cpus`, `secure_access`, and the per-CPU `pmu_hw_events->irq` values.

## Control Flow
`arm_pmu_device_probe` allocates an ARM PMU, attaches the platform device as its parent, and parses interrupts. With no IRQs, it marks the PMU as `PERF_PMU_CAP_NO_INTERRUPT`, assumes all CPUs are supported, and allows counting without sampling. With one per-CPU-devid IRQ, it copies the IRQ affinity mask to `supported_cpus` and assigns the same IRQ to all covered CPUs. Otherwise, it walks each IRQ resource, rejects multiple PPIs or mixed PPI/SPI descriptions, maps each interrupt to a CPU through `interrupt-affinity` when present or by resource order when absent, and records one IRQ per CPU.

After IRQ parsing, OF match data supplies the PMU init callback when a compatible string matched. The probe also reads `secure-reg-access`, ignoring it on ARM64. If no OF init callback exists but a probe table was supplied, all CPUs are tentatively supported and `probe_current_pmu` compares the current CPU ID against table masks before calling the matching init routine.

Once hardware initialization succeeds, the file requests all per-CPU IRQs through `armpmu_request_irq`, registers the PMU with `armpmu_register`, and unwinds IRQs and allocation on failure.

## Dependencies
The code depends on platform IRQ resource APIs, device tree match data and phandle parsing, `interrupt-affinity` CPU nodes, IRQ affinity helpers, per-CPU PMU storage from the common ARM PMU core, CPUID reads for legacy probing, and architecture driver-provided `pmu_probe_info` or OF init callbacks.

## Integration Points
Architecture-specific platform drivers call this helper from their `.probe` functions. Device-tree PMU nodes provide compatible strings, IRQs, optional `interrupt-affinity`, and optional `secure-reg-access`. The common ARM PMU core supplies allocation, IRQ request/free, and perf registration. The per-CPU IRQ state populated here is consumed by common CPU hotplug startup/teardown.

## Risks
When `interrupt-affinity` is absent, CPU-to-IRQ mapping falls back to logical IRQ order and is explicitly fragile. Multiple PPIs or mismatched SPI/PPI resources are rejected. Missing IRQs disable sampling but still allow counting, which can surprise tests expecting overflows. A CPU phandle that cannot map to a logical CPU is skipped if it resolves beyond `nr_cpu_ids`. `secure-reg-access` is meaningful only on 32-bit ARM and is ignored on ARM64 to avoid invalid secure-register assumptions.

## Test/Build Signals
Build coverage comes from ARM PMU platform drivers using this helper. Runtime tests should cover no-IRQ PMUs, one PPI with affinity, one SPI per CPU with and without `interrupt-affinity`, duplicate CPU IRQ detection, invalid PPI/SPI mixes, secure-reg-access handling on ARM and ARM64, CPUID-table probing for XScale, IRQ request failure unwind, and successful sysfs `cpus` mask population after registration.
