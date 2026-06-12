# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/mem_protect.h

## Purpose
This header declares the pKVM memory-ownership and stage-2 memory-protection interface used by nVHE hyp code.

## Important APIs/Data Structures
- `struct host_mmu` packages host `kvm_arch`, stage-2 pgtable, mm ops, and a lock.
- `enum pkvm_component_id` defines lock-ordering participants: host, hyp, and guest.
- Declares many ownership transition APIs such as `__pkvm_host_share_hyp()`, `__pkvm_host_donate_guest()`, `__pkvm_host_unshare_guest()`, and page-state helpers like `host_stage2_idmap_locked()`.
- Inline `__load_host_stage2()` programs the host stage-2 or clears `VTTBR_EL2`.

## Control Flow
- The declarations imply three main flows: initialization/finalization, memory ownership transitions between components, and host/guest stage-2 fault handling.
- `__load_host_stage2()` fast-paths based on `kvm_protected_mode_initialized`.

## Dependencies
- Includes KVM host structures, pgtable definitions, pKVM VM/vCPU structures, and EL2 spinlocks.

## Integration Points
- Implemented by `hyp/nvhe/mem_protect.c`.
- Used by host trap handlers, pKVM setup code, and guest memory sharing/reclaim paths.

## Risks
- The API surface is security sensitive because it defines who owns and can access pages across host, hyp, guests, and FF-A.
- Lock ordering between components is explicit and must remain consistent.

## Test/Build Signals
- Optional selftest hooks are exposed under `CONFIG_NVHE_EL2_DEBUG`.
- Functional coverage depends on pKVM ownership selftests and memory-sharing workflows.
