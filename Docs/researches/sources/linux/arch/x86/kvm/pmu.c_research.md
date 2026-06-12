# Research: sources/linux/arch/x86/kvm/pmu.c

## Purpose
`pmu.c` is KVM x86’s generic PMU core. It negotiates host/KVM PMU capability exposure, manages perf-backed and mediated virtual counters, handles PMU MSRs and RDPMC, emulates selected retired-instruction/branch counters in software, delivers PMIs, and applies VM-level PMU event filters.

## Important APIs/data structures
- Capability globals: `kvm_host_pmu`, `kvm_pmu_cap`, and `kvm_pmu_eventsel`.
- Vendor abstraction: `struct kvm_pmu_ops kvm_pmu_ops`, updated through `kvm_pmu_ops_update()` and used via static-call wrappers.
- Counter management helpers: `pmc_reprogram_counter()`, `pmc_pause_counter()`, `pmc_resume_counter()`, `pmc_release_perf_event()`, `pmc_stop_counter()`, `pmc_update_sample_period()`, and `pmc_write_counter()`.
- Main public entry points: `kvm_init_pmu_capability()`, `kvm_handle_guest_mediated_pmi()`, `kvm_pmu_handle_event()`, `kvm_pmu_rdpmc()`, `kvm_pmu_get_msr()`, `kvm_pmu_set_msr()`, `kvm_pmu_refresh()`, `kvm_pmu_init()`, `kvm_pmu_cleanup()`, `kvm_pmu_destroy()`, `kvm_vm_ioctl_set_pmu_event_filter()`, `kvm_pmu_instruction_retired()`, `kvm_pmu_branch_retired()`, `kvm_mediated_pmu_load()`, and `kvm_mediated_pmu_put()`.
- Event-filter helpers operate on `struct kvm_x86_pmu_event_filter` and include `prepare_filter_lists()`, `filter_contains_match()`, `is_gp_event_allowed()`, and `is_fixed_event_allowed()`.

## Control flow
- Capability init reads host PMU support from perf, rejects unsupported or hybrid cases, intersects hardware capability with KVM/vendor limits, and precomputes raw encodings for emulated events.
- Each vCPU PMU is initialized/reset/refreshed via vendor ops plus generic bookkeeping. Refresh clears all counters, rebuilds masks/valid-index bitmaps, and enables GP global-control bits by default when architecturally required.
- Runtime PMU work centers on `kvm_pmu_handle_event()`, which processes the `reprogram_pmi` bitmap, reprograms or refreshes perf events, opportunistically cleans unused counters, and recomputes which counters can be emulated for instruction/branch retirement.
- Hardware overflow callbacks (`kvm_perf_overflow()`) set PMI/request bits; software-emulated events increment selected PMCs via `kvm_pmu_trigger_event()` and `kvm_pmu_incr_counter()`.
- Guest RDPMC and PMU MSRs are handled by generic code plus vendor hooks, with special cases for VMware pseudo-PMCs and global-control/global-status MSRs.
- VM ioctl filtering copies the userspace filter, normalizes/sorts include and exclude lists, swaps the RCU pointer, forces all vCPUs to reprogram counters, and requests PMU refresh.
- Mediated PMU load/put explicitly switches guest PMU state into and out of hardware/perf context on vCPU entry/exit.

## Dependencies
- Deeply tied to Linux perf (`perf_event_create_kernel_counter()`, pause/enable/read helpers, guest-context helpers).
- Uses x86/KVM facilities from `x86.h`, `cpuid.h`, `lapic.h`, and vendor `kvm_pmu_ops`.
- Depends on vCPU PMU state structures and bitmaps declared in core KVM headers and `pmu.h`.

## Integration points
- This is the generic PMU layer shared by Intel and AMD vendor backends.
- Hooks into vCPU run-loop request processing via `KVM_REQ_PMU` and `KVM_REQ_PMI`.
- Integrates with userspace through PMU CPUID exposure and `KVM_SET_PMU_EVENT_FILTER`-style ioctl handling.
- Feeds fastpath instruction/branch retirement accounting used by instruction emulation/execution paths.

## Risks
- Perf-backed counters and software-emulated counts must stay consistent; incorrect pause/resume or overflow logic could double-count or miss PMIs.
- Event filters are SRCU/RCU swapped and can change at runtime; stale bitmap assumptions are explicitly avoided but still a maintenance hazard.
- Mediated PMU handling is highly hardware-specific and must carefully clear/reload global state to avoid host/guest event leakage.
- Hybrid PMUs are intentionally disabled because current KVM APIs cannot describe them safely.

## Test/build signals
- The file is rich in defensive checks: `WARN_ON_ONCE`, `KVM_BUG_ON`, `printk_once`, and explicit capability zeroing on unsupported hardware.
- Many public functions are exported for KVM-internal use, and static-call wiring shows vendor specializations are expected.
- Traceability comes indirectly from PMU requests, perf callbacks, and explicit counter bitmaps that can be inspected in debugging.
