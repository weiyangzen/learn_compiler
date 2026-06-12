# Research: sources/linux/arch/powerpc/kvm/book3s_mmu_hpte.c

## Purpose
This file maintains the PR-mode hashed PTE cache used by Book3S KVM. It indexes guest-to-host mappings in several hash tables so shadow translations can be invalidated efficiently by effective address, virtual page number, or physical address range.

## Important APIs/Data Structures
- Cache lifecycle:
  - `kvmppc_mmu_hpte_init()`
  - `kvmppc_mmu_hpte_destroy()`
  - `kvmppc_mmu_hpte_sysinit()`
  - `kvmppc_mmu_hpte_sysexit()`
- Cache allocation and insertion:
  - `kvmppc_mmu_hpte_cache_next()`
  - `kvmppc_mmu_hpte_cache_free()`
  - `kvmppc_mmu_hpte_cache_map()`
- Invalidation entry points:
  - `kvmppc_mmu_pte_flush()`
  - `kvmppc_mmu_pte_vflush()`
  - `kvmppc_mmu_pte_pflush()`
- Key data:
  - `struct hpte_cache`
  - Per-vCPU hash tables in `struct kvmppc_vcpu_book3s`
  - Global slab cache `hpte_cache`

## Control Flow
- New shadow mappings are inserted with `kvmppc_mmu_hpte_cache_map()`:
  - acquires `vcpu3s->mmu_lock`,
  - hashes the entry by effective address and virtual page in multiple forms,
  - links the same cache object into all relevant hlist buckets,
  - increments `hpte_cache_count`.
- `invalidate_pte()` is the common removal path:
  - asks the architecture MMU backend to invalidate the host-side mapping with `kvmppc_mmu_invalidate_pte()`,
  - removes the entry from every hash list under `mmu_lock`,
  - frees it with `kfree_rcu()`.
- Flush APIs choose a search strategy based on the mask:
  - `kvmppc_mmu_pte_flush()` handles effective-address invalidation.
  - `kvmppc_mmu_pte_vflush()` handles guest virtual page invalidation, including a 64K-specific hash on 64-bit.
  - `kvmppc_mmu_pte_pflush()` linearly scans the long-vpage hash tables to invalidate any mapping whose real address falls in a physical range.
- If the cache reaches `HPTEG_CACHE_NUM`, `kvmppc_mmu_hpte_cache_next()` forces a full flush before allocating a new cache object.

## Dependencies
- Depends on PR-mode MMU data and helpers from `<asm/kvm_ppc.h>` and `<asm/kvm_book3s.h>`.
- Uses Linux hashing, slab allocation, spin locks, RCU hlist traversal, and `kfree_rcu()`.
- Delegates architecture-specific invalidation details to `kvmppc_mmu_invalidate_pte()`.
- Emits tracepoints through `trace_pr.h`.

## Integration Points
- Called by the PR-mode MMU implementation when shadow PTEs are created or need to be invalidated.
- Used indirectly by:
  - vCPU request handling (`KVM_REQ_TLB_FLUSH`) in `book3s_pr.c`
  - MMU notifier paths that flush by physical GFN range
  - guest page-fault handling when stale writable/read-only mappings must be dropped

## Risks
- Physical-range invalidation is a full linear scan over the long-vpage hash tables, so it scales poorly under heavy invalidation pressure.
- Cache exhaustion triggers a full flush rather than eviction of a subset, which is simple but can be expensive.
- Unexpected masks only hit `WARN_ON(1)` paths, meaning callers must stay disciplined about the supported mask set.
- Correctness relies on all hash memberships being removed together; partial removal would leave stale mappings reachable from another index.

## Test/Build Signals
- Build coverage is tied to PR Book3S MMU support and the availability of the hash-table constants/macros.
- Tracepoints `trace_kvm_book3s_mmu_map/invalidate/flush` provide runtime visibility into mapping churn.
- Functional signals include correct guest page-fault recovery, proper invalidation after memslot unmap/dirty-log operations, and no stale shadow translations after TLB flush requests.
