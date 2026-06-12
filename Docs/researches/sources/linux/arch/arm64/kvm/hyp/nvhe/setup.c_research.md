# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/setup.c

## Purpose
This file orchestrates the full transition from early temporary EL2 execution into the finalized pKVM runtime environment. It partitions the donated memory pool, rebuilds the hyp page tables, maps core regions and percpu state, initializes host stage-2 and FF-A support, fixes ownership/refcounts, and then switches into the new page tables permanently.

## Important APIs/data structures
- Global setup state includes `hyp_nr_cpus`, `vmemmap_base`, `vm_table_base`, `hyp_pgt_base`, `host_s2_pgt_base`, `selftest_base`, `ffa_proxy_pages`, and the final `hpool`.
- `divide_memory_pool()` assigns slices of the donated setup region to selftest storage, vmemmap backing, VM table, hyp page tables, host stage-2 page tables, and FF-A proxy pages.
- `recreate_hyp_mappings()` rebuilds the full hyp stage-1 mappings and per-CPU stacks.
- `fix_host_ownership()` and `fix_hyp_pgtable_refcnt()` reconcile runtime ownership/refcount state after migrating away from the early allocator.
- `__pkvm_init()` is the entry point invoked from `hyp-main.c`, and `__pkvm_init_finalise()` completes the switch after `__pkvm_init_switch_pgd`.

## Control flow
- `__pkvm_init()` validates setup parameters, initializes the global hyp page-table lock, slices the donated memory pool, rebuilds all required hyp mappings, updates per-CPU init parameters, and then jumps through the idmapped page-table switch helper.
- `__pkvm_init_finalise()` runs after the TTBR switch with the final mappings active, installs the permanent buddy allocator, initializes host stage-2, patches page-table refcounts, creates fixmaps, reconciles host ownership from hyp mappings, initializes the FF-A proxy, publishes the VM table, and runs the ownership selftest.
- The function never returns normally to its caller; instead it writes the result into the saved host context and tail-returns to EL1 through `__host_enter`.

## Dependencies
- Heavily depends on `mm.c`, `page_alloc.c`, `mem_protect.c`, `pkvm.c`, `ffa.c`, and the assembly page-table switch helper in `hyp-init.S`.
- Uses per-CPU `kvm_init_params` from `hyp-main.c` and percpu ranges from the linked hyp image.
- SVE support uses host-side `kvm_host_data` mappings when present.

## Integration points
- This file is the main consumer of almost every other runtime-building helper in the `nvhe` directory.
- Successful completion is what makes later host hypercalls, PSCI handling, tracing, and protected VM lifecycle operations possible.

## Risks
- The setup sequence is long and stateful; a failure partway through can leave partially initialized global state that later code must not assume is valid.
- Ownership/refcount reconciliation bridges the early allocator and the final allocator, so mismatches here would destabilize every later page-table operation.
- The final page-table switch is an ABI boundary between C and assembly and must preserve enough state to return cleanly to the host.

## Test/build signals
- `BUG_ON(kvm_check_pvm_sysreg_table())` makes sysreg policy table consistency a hard setup-time requirement.
- `pkvm_ownership_selftest()` runs as part of initialization in debug builds, providing runtime coverage of the memory-state machine.
- The return path always writes an EL2 result into host registers, which is the visible success/failure signal to the host-side setup caller.
