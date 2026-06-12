# Research: sources/linux/arch/x86/kvm/kvm_onhyperv.h

## Purpose
This header exposes the x86 KVM-on-Hyper-V optimization hooks and provides the inline helper that allocates the Hyper-V partition assist page needed before direct L2 TLB flush can be enabled.

## Important APIs/data structures
- Public declarations are `hv_flush_remote_tlbs_range()`, `hv_flush_remote_tlbs()`, and `hv_track_root_tdp()`.
- `hv_get_partition_assist_page()` lazily allocates a single shared `struct hv_partition_assist_pg` page and returns its physical address.
- The disabled-config branch provides no-op or `-EOPNOTSUPP` stubs when `CONFIG_HYPERV` is not enabled.

## Control flow
- On Hyper-V-enabled builds, callers can request remote flushes or root tracking directly.
- The assist-page helper checks whether the shared page already exists, allocates it with `kzalloc(PAGE_SIZE, GFP_KERNEL_ACCOUNT)` if not, and returns `INVALID_PAGE` on allocation failure.
- In non-Hyper-V builds, callers compile against the same interface but get stub behavior.

## Dependencies
- Depends on Hyper-V host support being enabled and on KVM architecture state containing `hv_pa_pg`.
- Uses page allocation and physical-address conversion helpers.

## Integration points
- Paired with `kvm_onhyperv.c` for the actual flush implementation.
- The assist-page helper is consumed by nested/direct-flush enablement paths that need to satisfy Hyper-V TLFS requirements even though KVM does not otherwise use the page contents.

## Risks
- The helper uses lazy shared allocation without external synchronization in this header, so callers rely on acceptable duplicate-allocation races or higher-level serialization.
- Returning a physical address to a shared page couples the VM architecture state to Hyper-V TLFS requirements that may evolve.

## Test/build signals
- `IS_ENABLED(CONFIG_HYPERV)` clearly splits the real implementation from stubs.
- The stubbed branch makes cross-config compile coverage straightforward.
