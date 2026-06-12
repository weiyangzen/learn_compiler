# Research: sources/linux/arch/x86/kernel/cpu/perfctr-watchdog.c

## Purpose
This file provides a tiny coordination layer for x86 NMI watchdog and other low-level users of performance counter MSRs. It does not program counters itself; it only tracks reservation ownership for performance counter registers and event-select registers so multiple subsystems do not collide.

## Important APIs/data structures
- `perfctr_nmi_owner` and `evntsel_nmi_owner`: global bitmaps keyed by a normalized MSR index.
- `nmi_perfctr_msr_to_bit()` and `nmi_evntsel_msr_to_bit()`: vendor/family-specific MSR-to-bit translators.
- Exported interfaces:
  - `reserve_perfctr_nmi()`
  - `release_perfctr_nmi()`
  - `reserve_evntsel_nmi()`
  - `release_evntsel_nmi()`

## Control flow
Callers pass an MSR number. The helper maps the MSR to a bitmap position based on `boot_cpu_data` vendor/family and architectural perfmon support. `reserve_*()` uses `test_and_set_bit()` and succeeds only on the first claimant. `release_*()` clears the ownership bit. Unknown or unmanaged MSRs are treated as outside allocator scope.

## Dependencies
- `boot_cpu_data`, `cpu_has()`, x86 MSR constants from perf/APIC headers.
- Generic bitmap operations and symbol export support.

## Integration points
- Exported symbols allow watchdog/perf/NMI-related code elsewhere in x86 to serialize access to shared MSRs.
- Logic depends on CPU feature enumeration already being complete.

## Risks
- The `counter > NMI_MAX_COUNTER_BITS` bound is easy to misread and is coupled to fixed bitmap sizing.
- Vendor/family mapping tables must stay aligned with MSR layouts; stale mappings would create false sharing or untracked registers.
- There is no richer ownership metadata, only a claimed/free bit.

## Test/build signals
- Built as normal x86 CPU support code; no standalone test hooks.
- Uses `EXPORT_SYMBOL`, so unresolved symbol or linker issues would surface at build time if interfaces drift.
