# Research: sources/linux/include/xen/xen-ops.h

## Purpose
`xen-ops.h` collects Linux Xen runtime operation declarations and inline helpers for suspend/resume, per-VCPU state, stolen time, foreign frame remapping, EFI setup, preemptible hypercalls, and restricted virtio memory access.

## Important APIs/data structures
- Per-CPU declarations: `xen_vcpu` and `xen_vcpu_id`, with `xen_vcpu_nr()`.
- Lifecycle hooks: `xen_arch_pre_suspend()`, `post_suspend()`, `resume()`, `suspend()`, `xen_reboot()`, and resume notifier registration.
- Time/accounting: `xen_vcpu_stolen()`, `xen_setup_runstate_info()`, `xen_steal_clock()`, and `xen_manage_runstate_time()`.
- Foreign mapping helpers: `xen_remap_domain_gfn_array()`, `xen_remap_domain_mfn_array()`, `xen_remap_domain_gfn_range()`, and unmap/xlate helpers.
- Preemptible hypercall markers and `xen_virtio_restricted_mem_acc()`.

## Control flow
Callers use configuration-sensitive helpers that dispatch based on `xen_pv_domain()` and `CONFIG_XEN_AUTO_XLATE`. PV paths map PFNs/MFNs through `xen_remap_pfn`; auto-translated guests use xlate helpers. Suspend/resume paths call architecture and timer hooks in lifecycle order.

## Dependencies
The header depends on Linux percpu/notifier/EFI/virtio headers, Xen feature and VCPU interfaces, and architecture Xen interfaces.

## Integration points
It is a central include for Xen architecture, timekeeping, grant/foreign mapping, EFI, virtio, and suspend/resume subsystems.

## Risks
Mapping helper selection is domain-type-sensitive; using MFN helpers on auto-translated guests returns unsupported or maps incorrectly. `xen_remap_domain_gfn_array()` intentionally `BUG_ON`s missing per-frame error storage for PV callers.

## Test/build signals
Build coverage spans many Xen configs. Runtime signals include successful suspend/resume, valid stolen-time reporting, correct foreign mappings, and expected `-EOPNOTSUPP` from unsupported mapping modes.
