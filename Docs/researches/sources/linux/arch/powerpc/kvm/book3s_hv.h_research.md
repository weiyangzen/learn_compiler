# Research: sources/linux/arch/powerpc/kvm/book3s_hv.h

## Purpose

`book3s_hv.h` is a compact internal interface header for the Book3S HV backend. It defines saved host register state used across guest entry/exit, declares helper routines implemented elsewhere, and provides inline accessors that couple vCPU state mutation with nested-virtualization dirty tracking and cached reload behavior.

## Important APIs And Data Structures

- `struct p9_host_os_sprs`: captures privileged host OS SPR state that must be preserved across guest execution, including IAMR/AMR and PMU-related MMCR/PMC/SIAR/SIER/SDAR state.
- `nesting_enabled(struct kvm *kvm)`: inline policy helper that enables nesting only when the VM requested it and the VM is radix.
- State-transition declarations:
  - `load_vcpu_state()`
  - `store_vcpu_state()`
  - `save_p9_host_os_sprs()`
  - `restore_p9_host_os_sprs()`
  - `switch_pmu_to_guest()`
  - `switch_pmu_to_host()`
- Timing hooks:
  - `accumulate_time()`
  - `start_timing()`
  - `end_timing()`
  - These collapse to no-ops unless `CONFIG_KVM_BOOK3S_HV_P9_TIMING` is enabled.
- Inline nested-aware accessors:
  - `__kvmppc_set_msr_hv()` / `__kvmppc_get_msr_hv()`
  - Macro-generated scalar accessors such as `kvmppc_set_hfscr_hv()`, `kvmppc_get_dscr_hv()`, `kvmppc_set_ppr_hv()`
  - Macro-generated array accessors for `mmcr[]`, `sier[]`, and `pmc[]`

## Control Flow

- There is no top-level runtime algorithm in the header.
- The inline setters update a field in `vcpu->arch` or `vcpu->arch.shregs`, then immediately call `kvmhv_nestedv2_mark_dirty(...)` so nested state synchronization knows the guest-visible field changed.
- The inline getters first invoke `kvmhv_nestedv2_cached_reload(...)` or warn on reload failure, then return the cached field from the vCPU structure.
- Timing macros either funnel into `accumulate_time()` or compile away entirely depending on configuration.

## Dependencies

- Includes `asm/guest-state-buffer.h`.
- Relies on `struct kvm`, `struct kvm_vcpu`, `kvm_is_radix()`, and nested-v2 helpers such as `kvmhv_nestedv2_mark_dirty()` and `kvmhv_nestedv2_cached_reload()`.
- Uses generated guest-state identifiers like `KVMPPC_GSID_MSR`, `KVMPPC_GSID_MMCR`, `KVMPPC_GSID_PMC`, and similar per-register IDs.
- Depends on optional timing support controlled by `CONFIG_KVM_BOOK3S_HV_P9_TIMING`.

## Integration Points

- Included by HV backend implementation files to keep register access consistent.
- Serves as the contract between generic HV run logic and lower-level state save/restore code for POWER9 host registers and PMU switching.
- Encodes the fact that many HV register accesses are also nested-state synchronization events, not simple field writes.

## Risks

- The accessor macros are concise but easy to misuse; choosing the wrong guest-state identifier would silently desynchronize nested state tracking.
- Getter paths assume cached reload succeeds; the `WARN_ON` shows that failure is considered exceptional but still possible.
- Because the header hides dirty-marking inside inline setters, bypassing these helpers elsewhere in the backend would create state drift that is hard to debug.
- Timing hooks compile out entirely in many builds, so code must not rely on side effects from those macros.

## Test/Build Signals

- The file’s behavior changes materially with `CONFIG_KVM_BOOK3S_HV_P9_TIMING`, making configuration coverage important.
- Presence of `WARN_ON` in getter helpers is a runtime correctness signal for nested-state cache reload failures.
- Successful compilation depends on the surrounding nested-v2 infrastructure and guest-state ID definitions being kept in sync with these accessor macros.
