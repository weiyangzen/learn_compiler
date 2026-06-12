# Research: sources/linux/drivers/perf/arm_spe_pmu.c

## Purpose
This file implements the perf PMU driver for the ARMv8.2 Statistical Profiling Extension. Unlike simple counting PMUs, it produces instruction/data profiling records into perf AUX buffers, programs SPE filter and sampling registers, handles per-CPU buffer-management interrupts, probes SPE feature registers, and registers one `arm_spe_<idx>` PMU per discovered SPE device.

## Important APIs/Data Structures
`struct arm_spe_pmu` stores the perf PMU, platform device, supported CPU mask, hotplug node, per-CPU PPI, PMS version, minimum period, counter size, feature flags, unsupported-event-filter mask, maximum record size, required buffer alignment, and per-CPU `perf_output_handle` storage. `struct arm_spe_pmu_buf` represents a mapped AUX buffer with page count, snapshot mode, and virtual base.

Perf callbacks include `arm_spe_pmu_event_init`, `arm_spe_pmu_add`, `arm_spe_pmu_del`, `arm_spe_pmu_start`, `arm_spe_pmu_stop`, `arm_spe_pmu_read`, `arm_spe_pmu_setup_aux`, and `arm_spe_pmu_free_aux`. Sysfs exposes `cpumask`, `caps` such as `arch_inst`, `ernd`, `count_size`, `min_interval`, `event_filter`, and format fields for PMSCR/PMSFCR/PMSEVFR/PMSNEVFR/PMSDSFR/PMSLATFR controls.

## Control Flow
Device probe rejects systems where KPTI makes the profiling buffer inaccessible from EL0, allocates the PMU object and per-CPU handles, parses a per-CPU PPI and affinity mask, probes hardware on one supported CPU, requests the per-CPU IRQ, registers CPU hotplug setup, and registers the perf PMU. Hardware probe reads `ID_AA64DFR0_EL1.PMSVer`, validates buffer ownership through `PMBIDR_EL1`, derives alignment, reads `PMSIDR_EL1` feature bits, decodes minimum interval, maximum record size, counter size, determines unsupported PMSEVFR bits by write/readback, and marks the device probed.

Event initialization validates PMU type and CPU mask, rejects unsupported event/filter bits, rejects idle exclusion and frequency-based sampling, checks optional filter features, validates discard and data-source filtering support, records whether context information may be traced, and requires kernel permission for physical-address or physical-counter timestamp tracing. Add marks the event stopped and, if requested, starts it on a supported CPU.

Start begins or configures an AUX output session, writes buffer base/limit, programs filter registers, reloads interval registers when requested, and enables profiling through PMSCR. Stop disables and drains SPE, services any pending buffer fault for the current AUX handle, records remaining interval count, and marks the event stopped. IRQ handling validates PMBSR, sets truncation/partial/collision AUX flags as needed, ends the current output segment, runs irq work, disables on fatal faults, or starts the next AUX segment after a full-buffer event.

AUX setup requires at least two pages, requires an even page count for snapshot mode, maps perf pages with `vmap`, and records snapshot mode. Buffer pointer helpers pad to alignment, avoid clobbering unread data, honor wakeup boundaries, clamp snapshot mode to half-buffer parseable regions, and mark truncation when space is exhausted.

## Dependencies
The driver depends on ARM64 SPE system registers, perf AUX buffer APIs, perf software context scheduling, per-CPU IRQ affinity, CPU hotplug, OF and platform-device matching, feature bits from CPUID/PMSIDR/PMBIDR/PMBSR, VM mapping helpers, kernel permission checks, context-ID configuration, and `linux/perf/arm_pmu.h` names for ACPI-created platform devices.

## Integration Points
Device-tree matching uses `arm,statistical-profiling-extension-v1`; ACPI systems can get a platform device from `arm_pmu_acpi.c` using `ARMV8_SPE_PDEV_NAME`. Perf users configure AUX tracing through this PMU's format fields and mmap an AUX buffer before enabling the event. CPU hotplug startup resets local SPE state and enables the per-CPU IRQ; teardown disables the IRQ and resets registers.

## Risks
The AUX trace format is not reverse-parseable, so snapshot-mode limits and padding are important for usable output. Buffer alignment, max record size, wakeup boundaries, and wrap handling must stay consistent or records can be truncated or overwritten. Fatal buffer faults require explicit disable/drain before clearing PMBSR. Frequency sampling is rejected because the driver cannot cheaply count records in AUX buffers for feedback. KPTI can make buffers inaccessible and prevents probe. Feature-gated format attributes must match hardware capability checks in event init.

## Test/Build Signals
Build coverage requires `CONFIG_ARM_SPE_PMU` on ARM64. Runtime tests should cover OF and ACPI platform binding, PPI affinity parsing, CPU hotplug setup/teardown, sysfs caps and format visibility with different PMSIDR features, AUX setup rejection for too few or odd snapshot pages, start/stop with normal and snapshot AUX buffers, buffer full IRQ continuation, truncation/collision flag reporting, unsupported filter rejection, physical-address and timestamp permission checks, discard mode, and probe failure when the buffer is owned by a higher exception level or KPTI blocks access.
