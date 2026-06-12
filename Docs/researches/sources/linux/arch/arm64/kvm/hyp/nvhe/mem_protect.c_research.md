# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/mem_protect.c

## Purpose
This is the core pKVM memory-ownership engine. It builds and maintains the host stage-2 page tables, allocates guest stage-2 tables, encodes host/hyp/guest ownership state in `struct hyp_page` and invalid PTE metadata, resolves host aborts lazily, and implements all major page donation/share/unshare/reclaim transitions.

## Important APIs/data structures
- `struct host_mmu host_mmu`, `host_s2_pool`, and per-CPU `current_vm` are the main global state for host and guest stage-2 operations.
- Initialization entry points are `kvm_host_prepare_stage2()`, `kvm_guest_prepare_stage2()`, and `__pkvm_prot_finalize()`.
- Host fault handling is centered on `handle_host_mem_abort()` and `host_stage2_idmap()`.
- Ownership transfer APIs include `__pkvm_host_donate_hyp()`, `__pkvm_hyp_donate_host()`, `__pkvm_host_share_hyp()`, `__pkvm_host_unshare_hyp()`, `__pkvm_host_share_ffa()`, `__pkvm_host_unshare_ffa()`, `__pkvm_host_donate_guest()`, `__pkvm_host_share_guest()`, `__pkvm_host_unshare_guest()`, `__pkvm_guest_share_host()`, and `__pkvm_guest_unshare_host()`.
- Reclaim and poisoning paths include `__pkvm_host_force_reclaim_page_guest()`, `__pkvm_host_reclaim_page_guest()`, and `__pkvm_vcpu_in_poison_fault()`.

## Control flow
- Host-side setup creates an idmapped host stage-2, backed by its own hyp buddy pool, and later finalization turns on `HCR_VM` and loads the host stage-2 on each CPU.
- Guest setup creates a per-VM stage-2 allocator and MM ops, with locks wrapped by `guest_lock_component()` to pin the current VM for guest allocator callbacks.
- Host abort handling decodes the fault IPA from `HPFAR_EL2`, lazily installs an idmapped host mapping for allowed RAM/MMIO ranges, and reinjects a same-level abort when the access should remain blocked.
- Ownership APIs follow a common pattern: validate range and current state under host/hyp/guest locks, update metadata or page tables, then adjust `struct hyp_page` state and page counts.
- Reclaim of guest-owned pages can either normal-unmap them or forcibly poison them first, using invalid guest PTE annotations and cache-cleaned zeroing to avoid stale data exposure.

## Dependencies
- Depends on hyp stage-1 mapping helpers from `mm.c`, the buddy allocator in `page_alloc.c`, and guest/host page-table walkers from the arm64 KVM page-table library.
- Uses trap reinjection helpers from `trap_handler.h` and low-level fault decoding via `hyp/fault.h`.
- Integrates with FF-A proxying, tracing, and VM lifecycle code through the exported transition helpers.

## Integration points
- `setup.c` calls the initialization entry points and runs `pkvm_ownership_selftest()` after ownership state has been wired up.
- `ffa.c` relies on the FF-A-specific host share/unshare helpers to expose pages transiently to secure world transactions.
- `pkvm.c` uses the guest donation/share/reclaim interfaces for protected-VM lifecycle and host/guest memshare hypercalls.
- `hyp-main.c` routes host data/instruction aborts into `handle_host_mem_abort()`.

## Risks
- Lock ordering across host, hyp, guest, and VM-table state is subtle; violating it would deadlock or produce partially applied ownership transitions.
- Invalid-PTE metadata encodes guest handle and GFN; a decode bug would misattribute ownership during reclaim.
- Forced reclaim and poisoned-page handling are security-sensitive because they try to guarantee the host cannot recover guest contents after reclaim.
- The host stage-2 lazily maps faulting ranges and may need to recycle MMIO mappings under memory pressure, so map granularity and force-PTE policy are correctness-critical.

## Test/build signals
- The file contains an extensive `CONFIG_NVHE_EL2_DEBUG` selftest (`pkvm_ownership_selftest`) that exercises most legal and illegal state transitions.
- Many paths use `WARN_ON()`/`BUG_ON()` around impossible page-table states, incorrect metadata, or reclaim invariants.
- Comments around memcache sizing and stage-2 map granularity document hidden contracts with KVM page-table helpers, which are effectively build/runtime invariants.
