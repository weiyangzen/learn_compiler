# Research: sources/linux/arch/powerpc/include/asm/kvm_book3s_64.h

## Purpose
Holds the heavy 64-bit Book3S/HV specialization for KVM. It defines nested-guest tracking, HPT/rmap helpers, page-size encoding logic, HPTE locking helpers, nested-rmap iteration, checkpoint copy helpers, and host-page-table lookup helpers used by radix and hash backends.

## Important APIs/Data Structures
Important types and helpers include `struct kvm_nested_guest`, `struct rmap_nested`, `for_each_nest_rmap_safe`, `try_lock_hpte()`, `unlock_hpte()`, `kvmppc_hpte_page_shifts()`, `compute_tlbie_rb()`, `hpte_rpn()`, `lock_rmap()`, `slot_is_aligned()`, `sanitize_msr()`, `copy_from_checkpoint()`, `copy_to_checkpoint()`, and the `find_kvm_*_pte()` family. The file also defines critical constants like `PPC_MIN_HPT_ORDER`, `HPTE_V_HVLOCK`, and nested-rmap encodings.

## Control Flow
Compile-time branching separates PR-possible shadow-vCPU behavior from HV-possible helpers. Runtime control flow centers on nested-guest lookup/refcounting, HPTE lock/update/unlock sequences, rmap locking during dirty/reference state updates, and page-size interpretation for TLB invalidation and host-page-table walks.

## Dependencies
Dependencies include hash-MMU definitions, page-table walking helpers, endian utilities, CPU feature helpers, `kvm_host.h`, and Book3S MMU structures. The file expects rich interaction with memslots, PACA state, and KVM guest-state checkpoint buffers.

## Integration Points
Integration points are dense: HPT management, nested virtualization, dirty logging, real-mode TLB invalidation, host/guest PTE synchronization, debugfs MMU reporting, and HV guest entry code all depend on these contracts.

## Risks
Risk is high because many helpers encode hardware-specific bit layouts and lockless assumptions. Errors in HPTE locking, page-size decoding, or nested-rmap iteration can corrupt host and guest translations, while checkpoint-copy mistakes can desynchronize nested guest state.

## Test/Build Signals
Build signals should cover Book3S 64-bit PR and HV builds, especially radix and hash MMU variants. Useful runtime signals include nested-guest bring-up, HPT resize or invalidate operations, dirty-log correctness, and page-fault handling across both radix and hash guests.
