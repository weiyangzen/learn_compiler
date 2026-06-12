# Research: sources/linux/arch/powerpc/perf/generic-compat-pmu.c

## Purpose
Provides a generic ISA v3 PowerPC PMU definition for systems without a more specific Book3S model driver. It exposes a stable set of architected events, alternatives, sysfs event/format metadata, and MMCR computation policy through the shared Book3S perf core.

## Important APIs/data structures
- Architected event enum values such as `PM_CYC`, `PM_INST_CMPL`, `PM_BR_MPRED_CMPL`, and `PM_DTLB_MISS`.
- `generic_event_alternatives[][]`: lists interchangeable event encodings.
- `generic_get_alternatives()`: delegates alternative enumeration to `isa207_get_alternatives()`.
- Sysfs attribute groups: `generic_compat_pmu_events_group`, `generic_compat_pmu_format_group`, and `generic_compat_pmu_caps_group`.
- Generic/cache mapping tables `compat_generic_events[]` and `generic_compat_cache_events[][][]`.
- `generic_compute_mmcr()`: wraps `isa207_compute_mmcr()` and forces `MMCR0_C56RUN`.
- `struct power_pmu generic_compat_pmu`: complete PMU descriptor consumed by `core-book3s.c`.

## Control flow
- Event attributes and format metadata are compiled into sysfs-visible groups for the PMU.
- Runtime event scheduling uses the shared Book3S core, which calls into this file’s constraint, alternative, and MMCR callbacks.
- `init_generic_compat_pmu()` checks for ISA 3.0 support, registers the PMU via `register_power_pmu()`, and exposes EBB support to userspace by setting `PPC_FEATURE2_EBB`.

## Dependencies
- Strongly depends on `isa207-common.h` helpers for constraints, alternatives, MMCR computation, and PMC disabling.
- Uses Book3S PMU registration from `core-book3s.c`.
- Expects ISA 3.0 architectural PMU features and SIER availability.

## Integration points
- Acts as the Book3S fallback PMU in `init_ppc64_pmu()` when no model-specific PMU initializes successfully.
- Exposes perf sysfs event names and format fields used by userspace tooling.
- Reuses the common Book3S runtime for interrupts, sampling, and event lifecycle.

## Risks
- As a compatibility PMU, it intentionally presents a reduced architected view; hardware-specific optimizations or events are unavailable.
- Event alternative handling and `MMCR0_C56RUN` policy must stay aligned with ISA rules or event scheduling can fail subtly.
- Sysfs metadata and event IDs must remain consistent for userspace compatibility.

## Test/build signals
- Registered only when `cpu_has_feature(CPU_FTR_ARCH_300)` succeeds.
- Presence of extensive sysfs attribute definitions shows this file is user-facing API surface, not just internal translation logic.
