# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/pkvm.c

## Purpose
This file manages protected-VM metadata and lifecycle inside EL2. It owns the VM handle table, tracks the currently loaded hyp vCPU on each physical CPU, initializes hyp-side VM/vCPU mirrors from host-donated memory, tears them down safely, and implements protected-guest HVC services such as memshare/memunshare.

## Important APIs/data structures
- `loaded_hyp_vcpu` is the per-CPU pointer to the currently loaded hyp vCPU.
- `vm_table_lock`, `vm_table`, `HANDLE_OFFSET`, and `RESERVED_ENTRY` define the protected VM handle namespace and publication rules.
- `pkvm_hyp_vm_table_init()`, `__pkvm_reserve_vm()`, `__pkvm_unreserve_vm()`, `__pkvm_init_vm()`, and `__pkvm_init_vcpu()` are the main creation APIs.
- `pkvm_load_hyp_vcpu()` / `pkvm_put_hyp_vcpu()` provide the load/unload contract used before and after running a protected vCPU.
- `__pkvm_start_teardown_vm()` and `__pkvm_finalize_teardown_vm()` enforce safe destruction once references drain.
- `kvm_handle_pvm_hvc64()` handles guest-visible KVM vendor hypercalls for feature discovery and page share/unshare.

## Control flow
- VM creation is split: the host first reserves a handle, then donates VM metadata memory and stage-2 PGD memory, then donates each vCPU structure separately.
- Publication is carefully staged: a reserved table entry becomes a real `pkvm_hyp_vm` only after stage-2 setup succeeds, and each `pkvm_hyp_vcpu` is published with `smp_store_release()`.
- Loading a vCPU grabs the VM-table lock, rejects dying VMs or already loaded vCPUs, stores backpointers, and raises a refcount on the owning VM.
- Teardown is two-phase: start marks the VM dying once no outstanding references exist, finalize flushes the VMID, removes the table entry, reclaims guest pages/page tables, returns metadata pages to host memcaches, and unpins host structures.
- Protected guest `MEM_SHARE` may either complete in EL2 or manufacture a guest fault/host exit so the page becomes mapped before retry.

## Dependencies
- Relies on `mem_protect.c` for stage-2 ownership transitions and reclaim operations.
- Uses `sys_regs.c` to build restricted ID register views and `switch.c`/`hyp-main.c` to consume load/run/unload hooks.
- Depends on shared-memory pin/unpin helpers and host-donated memory semantics from the pKVM mapping layer.

## Integration points
- `hyp-main.c` exposes many of these functions as host hypercalls.
- `setup.c` allocates the backing `vm_table` storage and calls `pkvm_hyp_vm_table_init()` during finalization.
- Guest HVC exits from `switch.c` route into `kvm_handle_pvm_hvc64()` for vendor KVM functions.

## Risks
- The handle table uses reserved placeholders and explicit publication ordering; races here would let the host observe half-initialized VM state.
- Donated metadata memory must be pinned/unpinned and zeroed correctly or host-visible aliasing and stale-data leaks become possible.
- Teardown depends on reference counts reaching zero before marking a VM dying; missing references could free live state, while leaked references permanently block teardown.

## Test/build signals
- `CONFIG_NVHE_EL2_DEBUG` adds a selftest VM/vCPU path that mirrors real-stage2 preparation for ownership tests.
- The code uses many explicit `-EINVAL`, `-ENOENT`, and `-ENOMEM` returns, which are part of the host/EL2 contract verified by callers in `hyp-main.c`.
- `BUILD_BUG_ON()` around the handle offset bounds protects the handle-space encoding at build time.
