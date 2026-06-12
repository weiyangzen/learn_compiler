# Research: sources/linux/arch/x86/events/intel/lbr.c

## Purpose
This file implements Intel Last Branch Record support for perf across several generations of Intel CPUs, including classic model-specific LBR and Architectural LBR. It covers hardware programming, save/restore across task switches, branch-stack capture and filtering, integration with PEBS, call-stack mode handling, and capability discovery for userspace branch sampling.

## Important APIs/Data Structures
- Hardware filter constants:
  - classic `LBR_*` bits for `MSR_LBR_SELECT`
  - architectural `ARCH_LBR_*` bits for `MSR_ARCH_LBR_CTL`
- State helpers:
  - `intel_pmu_lbr_reset_*()`, `intel_pmu_lbr_reset()`
  - `intel_pmu_lbr_save()/restore()`
  - `intel_pmu_lbr_enable_all()/disable_all()`
  - `intel_pmu_lbr_read_32()/read_64()/read()`
- Filter setup:
  - `intel_pmu_setup_sw_lbr_filter()`
  - `intel_pmu_setup_hw_lbr_filter()`
  - `intel_pmu_setup_lbr_filter()`
- Sample preparation helpers:
  - `intel_pmu_store_lbr()`
  - `intel_pmu_lbr_filter()`
  - `intel_pmu_lbr_save_brstack()`
  - `intel_pmu_store_pebs_lbrs()`
- Task-switch integration:
  - `intel_pmu_lbr_sched_task()`
  - per-task saved state via PMU task-context caches
- Initialization:
  - model-specific init functions like `intel_pmu_lbr_init_core()`, `intel_pmu_lbr_init_snb()`, `intel_pmu_lbr_init_skl()`, `intel_pmu_lbr_init_knl()`
  - `intel_pmu_lbr_init()`
  - `intel_pmu_arch_lbr_init()`
- Exported virtualization/KVM hook: `x86_perf_get_lbr()`.

## Control Flow
1. PMU-family init code selects a model-specific LBR initializer, which sets LBR depth, MSR bases, and filter maps.
2. `intel_pmu_lbr_init()` derives extra semantics from the enumerated LBR format, such as whether `from` carries flags, whether info MSRs exist, whether TSX bits are present, and whether sign-extension quirks need a static key.
3. For CPUs with Architectural LBR, `intel_pmu_arch_lbr_init()` queries CPUID leaf 28, validates optional XSAVE support, allocates the appropriate task-context cache layout, configures filter maps, and assigns architectural save/restore/read/reset hooks.
4. When an event with branch sampling is configured, `intel_pmu_setup_lbr_filter()` first converts `attr.branch_sample_type` into a software mask, then optionally programs a hardware filter encoding into `event->hw.branch_reg`.
5. On event add/remove, `intel_pmu_lbr_add()` and `intel_pmu_lbr_del()` track per-CPU LBR users, call-stack users, PEBS users, and schedule-callback requirements. First-user add may reset stale hardware state; branch-counter groups force reset on deletion of the leader.
6. On PMU enable, `intel_pmu_lbr_enable_all()` enables hardware capture unless virtualization has excluded host-side virtual LBR use. Disabling either clears classic LBR state or calls the architectural disable path.
7. On schedule switches, `intel_pmu_lbr_sched_task()` restores/saves per-task call-stack state when available; otherwise it resets LBR state on task switch because branch entries are not address-space tagged.
8. On sampling, `intel_pmu_lbr_read()` reads raw entries, skips work when all LBR users are PEBS-baseline users, and then applies `intel_pmu_lbr_filter()` to remove branch types that hardware filtering could not disambiguate.
9. Branch stacks are finally copied into perf sample data, with optional branch-counter reordering for branch-counter groups.

## Dependencies
- x86 perf core structures such as `cpu_hw_events`, perf task-context storage, and PMU descriptors.
- MSR access helpers and CPUID feature discovery.
- Branch classification helpers (`branch_type`, `common_branch_type`) from the x86 perf stack.
- XSAVE/XRSTORS support for Architectural LBR save/restore acceleration.
- PEBS integration through `intel_pmu_store_pebs_lbrs()` and PEBS baseline feature checks.
- KVM-facing export support via `EXPORT_SYMBOL_FOR_KVM`.

## Integration Points
- Serves perf branch-stack sampling by filling `cpuc->lbr_entries` and `cpuc->lbr_stack`.
- Supplies schedule callbacks required for LBR call-stack correctness.
- Shares state with PEBS so adaptive PEBS records can embed or reuse LBR stacks.
- Publishes architectural LBR layout details through `x86_perf_get_lbr()` for virtualization consumers.
- Uses PMU task-context caches to persist LBR state across task switches, especially for call-stack mode.

## Risks
- Correctness depends on subtle CPU-generation differences: classic vs architectural LBR, presence of info MSRs, TSX flags, timed LBR, branch-type encoding, and CPL/filter support.
- The code must actively reset or restore LBRs across context switches because hardware records are not address-space tagged. Missing a reset can leak stale branches between tasks.
- Hardware filtering is not sufficient on several CPUs, so `intel_pmu_lbr_filter()` performs software post-filtering and can compress the branch stack. Any decoding error there changes sample contents.
- The sign-extension quirk for `LBR_FORMAT_EIP_FLAGS2` is guarded by a static key and TSX availability. A wrong condition would corrupt branch addresses or flags.
- Branch-counter groups temporarily store counter metadata in `perf_branch_entry.reserved`, which is intentionally clever but fragile if the structure contract changes.

## Test/Build Signals
- Build signals:
  - Static keys `x86_lbr_mispred`, `x86_lbr_cycles`, `x86_lbr_type`, and `lbr_from_quirk_key` indicate optional fast paths gated by enumerated hardware support.
  - Model-specific init functions and filter maps make supported branch-sampling combinations explicit.
  - `WARN_ON_ONCE` guards detect counter/user underflows and malformed architectural LBR state sizes.
- Runtime signals:
  - `pr_cont()` strings such as `Architectural LBR` and `XSAVE` expose which LBR backend was selected.
  - Failure to support requested filters returns `-EOPNOTSUPP` or `-EINVAL` at event setup time.
  - LBR stacks are reset on specific add/del/switch cases, signaling how heavily runtime correctness depends on state hygiene.
  - Successful validation is observed through consistent `PERF_SAMPLE_BRANCH_STACK` output, correct call-stack restoration across task switches, and absence of branch-type/filter mismatches.
