# Research: sources/linux/arch/powerpc/kvm/trace_pr.h

## Purpose
Defines Book3S PR-mode KVM tracepoints for guest re-entry, MMU map/invalidate/flush activity, SLB translation events, and guest exit reporting.

## Important APIs/Data Structures
Events include `kvm_book3s_reenter`, `kvm_book3s_64_mmu_map`, `kvm_book3s_mmu_map`, `kvm_book3s_mmu_invalidate`, `kvm_book3s_mmu_flush`, `kvm_book3s_slb_found`, `kvm_book3s_slb_fail`, `kvm_book3s_slb_map`, `kvm_book3s_slbmte`, and `kvm_exit`. Payloads reference Book3S MMU structures such as `struct hpte_cache` and `struct kvmppc_pte`.

## Control Flow
The header is declarative: PR KVM code emits these events when shadow HPTEs are created or invalidated, SLB translations are found or allocated, guest exits occur, or the backend decides whether to re-enter the guest. Formatting relies on the shared `kvm_trace_symbol_exit` table from `trace_book3s.h`.

## Dependencies
Depends on `linux/tracepoint.h`, `trace_book3s.h`, and Book3S PR data structures that supply host VPNs, guest virtual page numbers, and fault/exit metadata.

## Integration Points
This header is the PR-side counterpart to `trace_hv.h`. It gives visibility into PR MMU behavior, especially HPTE cache management and SLB translation, which are central to Book3S PR execution.

## Risks
The trace payloads mirror nuanced MMU state, so stale field choices or changed semantics can make traces misleading. There is also conditional coverage for 64-bit Book3S MMU mapping, so trace availability depends on configuration.

## Test/Build Signals
The main build signal is successful trace generation in PR-capable Book3S builds. Runtime validation should show HPTE map/invalidate events, SLB resolution traces, and symbolic exit records during PR guest execution.
