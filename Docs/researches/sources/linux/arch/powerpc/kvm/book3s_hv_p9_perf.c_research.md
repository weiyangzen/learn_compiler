# Research: sources/linux/arch/powerpc/kvm/book3s_hv_p9_perf.c

## Purpose
This file handles POWER9/POWER10 PMU context switching for Book3S HV guests. It freezes counters safely, saves host PMU state before guest entry, loads guest PMU state on demand, and restores host PMU state on exit while preserving nested-guest workarounds and host VPA bookkeeping.

## Important APIs/Data Structures
- `freeze_pmu()`: normalizes PMU state into a frozen, non-sampling configuration before reading or after opportunistic guest access.
- `switch_pmu_to_guest()`: saves host PMU registers if the host uses the PMU, reflects `pmcregs_in_use` into the host lppaca on pseries, and loads guest PMU state when required.
- `switch_pmu_to_host()`: captures guest PMU state back into `vcpu->arch`, restores host PMU state, and manages lazy PMU enable semantics through `HFSCR_PM`.
- `struct p9_host_os_sprs`: carries the host PMU snapshot across a guest run.
- Guest PMU fields live in `vcpu->arch.pmc[]`, `mmcr[]`, `mmcra`, `sdar`, `siar`, and `sier[]`.

## Control Flow
- Before guest entry, `switch_pmu_to_guest()` checks the guest VPA's pinned lppaca to determine whether PMU registers should be considered live.
- If the host currently owns the PMU, the code snapshots MMCR/PMC/SIAR/SDAR/SIER state and calls `freeze_pmu()` to stop further counter updates before reading the rest.
- On pseries, it then flips `get_lppaca()->pmcregs_in_use` to the guest-visible value so firmware and nested guests observe consistent usage state.
- Guest PMU registers are loaded only if the guest declared PMU use or previously triggered an HFSCR PM fault, which allows lazy PMU exposure.
- On exit, `switch_pmu_to_host()` decides whether guest PMU state must be saved based on lppaca `pmcregs_in_use` and an optional nested-PMU workaround.
- If guest state is not being fully saved but the guest touched PMU SPRs, the code still freezes the PMU and clears `HFSCR_PM` for non-nested guests so later accesses refault lazily.
- Finally, if the host uses the PMU, the file restores the host PMU registers and restarts them in the original order.

## Dependencies
- PMU SPR definitions and architecture feature flags from `asm/pmc.h` and KVM PowerPC headers.
- `ppc_get_pmu_inuse()`, pinned VPA/lppaca state, and pseries-specific `get_lppaca()->pmcregs_in_use`.
- Optional `CONFIG_KVM_BOOK3S_HV_NESTED_PMU_WORKAROUND` behavior for old nested L1s.

## Integration Points
- Called directly by the POWER9 guest entry/exit path in `book3s_hv_p9_entry.c`.
- Uses `vcpu->arch.hfscr` to coordinate lazy PMU faults with the facility-unavailable path.
- Interacts with nested virtualization because older L1 hypervisors may fail to propagate PMU-in-use state correctly.

## Risks
- PMU state is a side-channel boundary. Failing to freeze or overwrite registers correctly can leak host counters or guest behavior across partition switches.
- Lazy PMU enablement relies on `HFSCR_PM` transitions that differ between nested and non-nested guests.
- Host and guest lppaca `pmcregs_in_use` values are part of the contract on pseries; breaking that synchronization changes observed PMU semantics.
- Architecture-version differences (`CPU_FTR_ARCH_31`) change which registers must be preserved.

## Test/Build Signals
- Compile-time signal: POWER9/POWER10 PMU support and optional nested PMU workaround support.
- Functional signal: guest PMU reads/writes, sampling behavior, and host perf sessions should all survive repeated guest entry/exit without cross-contamination.
- Regression signal: incorrect PMU freezing usually appears as lost PMU interrupts, stale counter values, or unexpected host/guest PMU accessibility.
