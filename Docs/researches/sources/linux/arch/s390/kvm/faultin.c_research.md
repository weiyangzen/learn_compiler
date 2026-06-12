# Research: sources/linux/arch/s390/kvm/faultin.c

## Purpose
`faultin.c` is the bridge between KVM host page faulting and s390 guest-map installation. It converts a guest frame number into a pinned host PFN, handles invalidate/retry races, optionally sets up asynchronous page faults, and links the resolved PFN into the guest `gmap`.

## Important APIs/Data Structures
- `kvm_s390_faultin_gfn()` is the main slow-path fault resolver.
- `kvm_s390_get_guest_page()` is a simpler helper that only acquires a guest page/PFN without linking it into the guest map.
- Both functions operate on `struct guest_fault`, which carries GFN, PFN, writability, page pointer, callback data, and retry state.

## Control Flow
- `kvm_s390_faultin_gfn()` accepts either a `vcpu` or a `kvm` pointer, resolves the active VM, and chooses an existing or temporary MMU cache.
- It first tries `gmap_try_fixup_minor()` under `mmu_lock` for dirty/young-only faults that can be fixed without faulting host memory.
- On the slow path it snapshots `mmu_invalidate_seq`, faults in the host PFN with `__kvm_faultin_pfn()`, and interprets special PFN error values.
- If the host fault requires I/O and the request allowed asynchronous pfault, the function tries `kvm_arch_setup_async_pf()` and falls back to synchronous faulting if async setup is not possible.
- After obtaining a valid PFN/page it rechecks invalidation races, then under `mmu_lock` calls `gmap_link()` to install the mapping and releases the faulted page with success/error-specific flags.
- `-ENOMEM` from `gmap_link()` is handled by topping up the MMU cache and retrying; `-EAGAIN` restarts the loop.

## Dependencies
- Core KVM PFN faulting helpers such as `__kvm_faultin_pfn()` and `kvm_release_faultin_page()`.
- `gmap.h` for `gmap_try_fixup_minor()` and `gmap_link()`.
- `trace.h` for major guest pfault tracing.
- `faultin.h` for shared declarations and inline helpers.

## Integration Points
- Memory-access and shadowing code in `gaccess.c` uses this file to ensure pages are present before copying or cmpxchg.
- Intercept handlers such as partial-execution recovery call the simple wrappers from `faultin.h` to pre-fault source and destination pages.
- `gmap.c` is the actual mapping backend; `faultin.c` mainly sequences retry, invalidation, and PFN acquisition around it.

## Risks
- Page lifetime handling is delicate: every retry path must release any faulted page exactly once.
- The invalidate-sequence protocol depends on paired memory barriers and both "unsafe" and locked retry checks.
- Async pfault setup is only valid for VCPU-backed requests; the function explicitly rejects VM-only async attempts.
- Error-code translation is KVM-specific, so callers must distinguish guest exceptions (`>0`) from host failures (`<0`).

## Test/Build Signals
- The file documents strict context requirements and enforces them with `lockdep_assert_held(&kvm->srcu)`.
- Tracepoints and per-vCPU pfault statistics give runtime visibility into the major-fault path.
- No standalone tests are present; correctness is exercised indirectly by guest page faults, dirty/write faults, and asynchronous pfault behavior.
