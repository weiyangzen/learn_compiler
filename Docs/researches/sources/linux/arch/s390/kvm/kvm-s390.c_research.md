# Research: sources/linux/arch/s390/kvm/kvm-s390.c

## Purpose

This file is the main architecture backend for s390 KVM VMs and VCPUs. It owns the s390-specific module initialization path, capability reporting, VM and VCPU creation/destruction, VM/vCPU ioctl handling, CPU model and facility configuration, memory-management hooks, protected-virtualization control, and the core guest run loop around SIE entry/exit.

In practical terms, `kvm-s390.c` is the file that turns generic KVM lifecycle events into IBM Z guest execution semantics. It creates the architecture state (`sca`, `sie_page2`, `gmap`, crypto control blocks), wires in the interrupt controller and PCI/AIV support, exposes the userspace ABI for s390-specific controls, and drives each VCPU through request handling, interrupt delivery, guest entry, intercept processing, and fault resolution.

## Important APIs and data structures

### Module and global capability setup

- `kvm_s390_init()` / `kvm_s390_exit()`
  Module entry and exit points. They validate host SIE support, derive the non-hypervisor facility mask, initialize the s390 backend, and register with generic KVM.
- `__kvm_s390_init()` / `__kvm_s390_exit()`
  Internal initialization and teardown for debug views, FLIC device ops, PCI/AIV support, GIB/GISA alerting, and TOD epoch notifier registration.
- `kvm_s390_cpu_feat_init()`
  Populates global capability bitmaps and subfunction arrays (`kvm_s390_available_cpu_feat`, `kvm_s390_available_subfunc`) from host facilities and CPACF queries.

### VM control surface

- `kvm_vm_ioctl_check_extension()`
  Reports the s390 capability set, including protected virtualization, memory operations, CPU model features, GISA-related features, and topology support.
- `kvm_arch_vm_ioctl()`
  Dispatches s390-specific VM ioctls such as interrupt injection, device attributes, storage key access, CMMA operations, PV commands, memory operations, key operations, and zPCI operations.
- Device-attribute handlers:
  `kvm_s390_vm_set_attr`, `kvm_s390_vm_get_attr`, `kvm_s390_vm_has_attr`.
  These route attribute groups for memory control, TOD, CPU model, crypto, migration, and CPU topology.

### VM state and lifecycle

- `kvm_arch_init_vm(struct kvm *kvm, unsigned long type)`
  Allocates and initializes VM-scoped s390 state: SCA, debug buffers, `sie_page2`, facility masks, CPU model defaults, crypto control blocks, floating-interrupt state, `gmap`, VSIE support, and optional GISA.
- `kvm_arch_destroy_vm()` / `kvm_arch_free_vm()`
  Tear down VM-scoped state, including PV cleanup, mmu notifier unregistration, adapters, floating interrupts, VSIE, and address-space structures.

### VCPU state and lifecycle

- `kvm_arch_vcpu_create()`, `kvm_arch_vcpu_destroy()`, `kvm_arch_vcpu_postcreate()`
  Allocate the SIE page, configure `run->kvm_valid_regs`, initialize interrupt and timer state, hook the VCPU into SCA/GMAP structures, and release that state on destruction.
- `kvm_s390_vcpu_setup()`
  Programs the SIE block with facility-dependent control bits, guest-diagnostic flags, CMMA support, crypto state, PCI interpretation bits, timers, and optional PV CPU creation.
- `kvm_s390_vcpu_start()` / `kvm_s390_vcpu_stop()`
  Manage the STOPPED/OPERATING state transition, including protected-guest UV state transitions and IBS enable/disable coordination across VCPUs.

### Run-loop and request machinery

- `kvm_arch_vcpu_ioctl_run()`
  Userspace entry point for running a VCPU. It validates sync-reg usage, loads VCPU context, synchronizes register state, invokes `__vcpu_run()`, and stores updated state back to `kvm_run`.
- `__vcpu_run(struct kvm_vcpu *vcpu)`
  Main execution loop: hold SRCU, run `vcpu_pre_run()`, enter SIE, process post-run exits/faults, and repeat until a userspace exit or error occurs.
- `vcpu_pre_run()`
  Completes async PF housekeeping, pushes selected GPRs into the SIE block, delivers pending interrupts, handles KVM requests, patches guest debug state, and prepares tracing/entry state.
- `vcpu_post_run()`
  Restores guest debug state, copies critical GPRs back out, handles machine-check returns, dispatches SIE intercepts, or resolves fault-driven exits.
- `kvm_s390_handle_requests()`
  Processes synchronous KVM requests such as prefix refresh, TLB flush, IBS toggles, migration state changes, and VSIE restart.

### Memory and fault handling

- `kvm_arch_prepare_memory_region()` / `kvm_arch_commit_memory_region()`
  Validate and commit memslot changes into the s390 DAT/gmap structures.
- `kvm_test_age_gfn()`, `kvm_age_gfn()`, `kvm_unmap_gfn_range()`
  Implement age/unmap hooks through gmap/DAT helpers.
- `kvm_s390_keyop()`, `kvm_s390_get_skeys()`, `kvm_s390_set_skeys()`
  Provide storage-key related VM operations.
- `kvm_s390_get_cmma_bits()`, `kvm_s390_set_cmma_bits()`
  Expose CMMA migration state collection and restoration.
- `kvm_s390_vm_mem_op_*()` and `kvm_s390_vcpu_mem_op()`
  Implement absolute and logical guest memory access ioctls, including cmpxchg and optional program-interrupt injection.
- `vcpu_post_run_handle_fault()` and `vcpu_dat_fault_handler()`
  Resolve SIE exits caused by secure/non-secure storage and translation/protection faults.

### Protected virtualization

- `kvm_s390_handle_pv()`
  Main VM-level PV command dispatcher for enable/disable, async cleanup, UV parameter loading, unpack/verify/reset/unshare, info queries, and VM dump operations.
- `kvm_s390_cpus_to_pv()` / `kvm_s390_cpus_from_pv()`
  Convert all VCPUs between protected and non-protected mode.
- `kvm_s390_handle_pv_vcpu_dump()`
  Per-vCPU dump command path.

## Control flow

### 1. Module bring-up and host capability discovery

Initialization starts in `kvm_s390_init()`. It first rejects hosts without SIE support, then folds in non-hypervisor-managed facility bits through `nonhyp_mask()`. `__kvm_s390_init()` performs the heavier architecture setup:

1. Register debug buffers and views.
2. Populate available CPU features and subfunctions.
3. Register the FLIC device type.
4. Initialize optional PCI/AIV infrastructure.
5. Initialize the GIB/GISA alert path.
6. Register a notifier so guest TOD epochs can be adjusted when host TOD changes.

This creates the global backend contract before any VM exists.

### 2. VM creation and default architecture state

`kvm_arch_init_vm()` translates a generic VM creation into s390-specific state:

1. Validate the VM type, including ucontrol constraints.
2. Allocate the SCA and per-VM debug area.
3. Allocate `sie_page2`, which stores facility lists, GISA, and CRYCB.
4. Build the guest-visible facility mask/list from host facilities and the static base/ext masks.
5. Initialize the CPU model defaults (`cpuid`, `ibc`, subfunctions, UV guest feature mask).
6. Initialize crypto state and optional zPCI interpretation.
7. Initialize floating interrupt queues and locking.
8. Create the guest `gmap` with a memory limit derived from either ucontrol or host addressability.
9. Configure ucontrol’s fake memslot or standard CRST hole tables.
10. Initialize VSIE and, if enabled, GISA state.

The result is a VM with a complete s390 execution model before the first VCPU exists.

### 3. VM attribute and ioctl control plane

The file centralizes most s390 VM controls in two layers:

- `kvm_arch_vm_ioctl()` dispatches explicit s390 ioctls.
- `KVM_{SET,GET,HAS}_DEVICE_ATTR` calls route to `kvm_s390_vm_{set,get,has}_attr()`.

Within that attribute plane:

- memory control toggles CMMA and guest memory limits,
- TOD control reads/writes guest epoch state,
- CPU model control reads/writes CPUID, IBC, facilities, feature bits, subfunctions, and UV guest features,
- crypto control toggles key-wrapping and AP interpretation,
- migration control flips migration mode and the CMMA dirty-tracking regime,
- CPU topology control updates the SCA topology-change report bit.

Most setters refuse changes after VCPUs are created, preserving a stable execution model once the guest starts.

### 4. Protected-virtualization state machine

`kvm_s390_handle_pv()` is effectively a VM-mode state machine for Ultravisor-backed guests:

- `KVM_PV_ENABLE`
  Disables THP/COW sharing behaviors incompatible with secure memory, initializes the UV VM, converts VCPUs to protected mode, and masks service interrupts.
- `KVM_PV_ASYNC_CLEANUP_PREPARE` / `...PERFORM`
  Convert CPUs back, set the VM aside, and later complete cleanup outside `kvm->lock`.
- `KVM_PV_DISABLE`
  Convert CPUs back and fully deinitialize protected state.
- `KVM_PV_SET_SEC_PARMS`, `UNPACK`, `VERIFY`, `PREP_RESET`, `UNSHARE_ALL`
  Forward UV operations after validating protected-state preconditions.
- `KVM_PV_INFO` and `KVM_PV_DUMP`
  Expose UV metadata and dump workflows to user space.

The control flow is defensive: PV commands usually take `kvm->lock`, manipulate host MM behavior, and preserve UV `rc`/`rrc` outputs for user space.

### 5. VCPU construction and architectural programming

`kvm_arch_vcpu_create()` allocates a dedicated SIE page, sets up register synchronization fields, initializes the prefix area and optional ucontrol child gmap, and then delegates to `kvm_s390_vcpu_setup()`.

`kvm_s390_vcpu_setup()` programs the SIE block based on VM facilities and host capabilities:

- baseline CPU flags (`ZARCH`, `SM`, `STOPPED`, `GED/GED2`),
- control bits for storage-key emulation, ESOP/host-protection interrupts, RI/GS/vector support, PFMFI, AIV, and migration-related facilities,
- hrtimer setup for clock comparator waiting,
- crypto and PCI interpretation state,
- optional CMMA control-block allocation,
- optional protected-CPU creation if the VM is already PV-enabled.

This file therefore owns almost all of the translation from abstract VM features to concrete SIE-block bits.

### 6. Run loop around SIE

`kvm_arch_vcpu_ioctl_run()` is the top-level VCPU execution API. After basic validation, it:

1. Loads the VCPU context.
2. Synchronizes userspace-supplied register state via `sync_regs()`.
3. Runs `__vcpu_run()`.
4. Stores architectural state back into `kvm_run` with `store_regs()`.
5. Converts internal errors into KVM userspace exits when needed.

`__vcpu_run()` is the key loop:

1. Hold `kvm->srcu` while preparing guest entry.
2. Call `vcpu_pre_run()`, which completes async PF bookkeeping, delivers pending interrupts from `interrupt.c`, handles synchronous KVM requests, and prepares guest-debug state.
3. Drop SRCU and transition into guest mode, including xfer-to-guest-mode work handling.
4. Disable local IRQs, stop host-side CPU-timer accounting, and enter `sie64a()` through `kvm_s390_enter_exit_sie()`.
5. Re-enable accounting and interrupts after SIE exits.
6. For protected guests, copy GPRs back from the PV shadow area and fence interrupt-enable bits after continuation-style PV intercepts.
7. Reacquire SRCU and run `vcpu_post_run()`.
8. Repeat until an intercept must be surfaced to userspace, a fault cannot be fully resolved in-kernel, or a signal/debug condition ends the loop.

This structure keeps memslot and gmap state stable during host-side preparation while still allowing direct guest execution without SRCU held.

### 7. Exit, intercept, and fault resolution

`vcpu_post_run()` handles three major post-SIE cases:

- host-reported machine-check return: reinject through `kvm_s390_reinject_machine_check()`,
- positive `icptcode`: pass to `kvm_handle_sie_intercept()` and surface `KVM_EXIT_S390_SIEIC` if the intercept must be handled by user space,
- no intercept code but host fault state present: resolve through `vcpu_post_run_handle_fault()`.

`vcpu_post_run_handle_fault()` interprets `current->thread.gmap_int_code` and can:

- destroy or import secure pages for PV guests,
- walk translation/protection faults through `vcpu_dat_fault_handler()`,
- inject an addressing program interrupt for SIE instruction faults,
- raise `SIGSEGV` for impossible or unrecoverable secure-storage violations.

The important pattern is that many guest memory faults are serviced transparently and only escalate to userspace or signals when they fall outside normal KVM recovery.

### 8. Memory-management integration

The file provides the glue between generic KVM memslots and s390 DAT/gmap state:

- `kvm_arch_prepare_memory_region()` rejects illegal ucontrol slots, blocks protected-guest slot changes, and disables migration mode if dirty logging assumptions are violated.
- `kvm_arch_commit_memory_region()` updates the guest DAT tables via `dat_create_slot()` and `dat_delete_slot()`.
- aging and unmap hooks delegate to gmap-aware helpers that preserve TLB coherency through the architecture’s own DAT machinery.

The memory-operation ioctls are layered separately:

- VM memops access absolute guest memory.
- VCPU memops access logical guest addresses or protected SIDAs.
- Both paths validate flags and sizes carefully before touching guest memory.

## Dependencies

### Internal KVM s390 components

- `kvm-s390.h` for architecture state, facility helpers, cpuflag helpers, request codes, and exported APIs.
- `gaccess.h`, `gmap.h`, and `faultin.h` for guest memory access, address-space management, and fault-in logic.
- `pci.h` for zPCI interpretation setup and VM ioctl operations.
- `interrupt.c` integration through functions like `kvm_s390_deliver_pending_interrupts()`, `kvm_s390_vcpu_has_irq()`, `kvm_s390_handle_wait()`, and GISA/GIB lifecycle helpers.
- `trace.h` and `trace-s390.h` for detailed tracepoint coverage across lifecycle, run, and PV flows.

### Kernel and architecture dependencies

- SIE and low-level s390 host facilities: SCLP, STP/TOD, CPACF, AP, Ultravisor, guarded storage, vector, and machine-check facilities.
- Generic KVM core for `kvm_init()`, memslot management, SRCU, requests, async page fault plumbing, and device/ioctl integration.
- MMU notifier and gmap infrastructure for protected virtualization and guest address-space mirroring.
- `debug_info_t` tracing infrastructure for backend-specific debug logs.

## Integration points

- Userspace ABI:
  nearly all s390-specific VM and VCPU ioctls terminate in this file, including CPU model configuration, protected-virtualization commands, memory operations, storage key operations, MP state, guest debug, and register synchronization.
- Interrupt subsystem:
  the run loop depends on `interrupt.c` for pending-interrupt delivery and wait/wakeup decisions, while async PF and PV flows inject interrupts back into that subsystem.
- Generic KVM lifecycle:
  VM/VCPU create, destroy, run, memory-slot updates, aging, and fault handling all pass through these hooks.
- Ultravisor integration:
  PV enable/disable, secure page import/export, UV info queries, and dump/reset flows are coordinated here.
- zPCI/AP/crypto support:
  this file configures CRYCB format/masks, AP interpretation, zPCI interpretation bits, and exposes related ioctls and attributes.
- SCA/GISA/GIB:
  VM and VCPU setup/teardown call into the alerting and interrupt-virtualization helpers defined elsewhere, making this file the lifecycle coordinator for those facilities.

## Risks

- This file is a convergence point for many independent features: PV, CMMA, VSIE, zPCI, AP, storage keys, async PF, and topology reporting. Feature interactions are a major maintenance risk because many setters intentionally refuse late changes or toggle shared SIE bits.
- The run loop depends on careful ordering between SRCU, local IRQ masking, CPU timer accounting, and guest/host register transfer. Reordering can create hard-to-debug races or stale state exposure.
- Protected virtualization adds a second execution model with different memory rules, interrupt rules, and teardown constraints. Paths that are harmless for a normal guest can be invalid or fatal for a protected guest.
- Migration mode, CMMA, and dirty logging are tightly coupled. Memslot changes can silently force migration-mode shutdown if dirty-logging invariants are broken.
- Several interfaces surface raw architecture state to user space, including CPU model facilities/subfunctions and low-level memops. Validation errors here can corrupt guest state or expose unsupported host features.
- Fault resolution can escalate to host signals for security/integrity failures in protected guests. That is correct defensively, but it means bad state transitions may terminate the hosting task rather than producing a clean guest-only failure.
- ucontrol mode has separate gmap translation semantics and fake memslot behavior. Changes tested only on standard KVM VMs may regress ucontrol-specific paths.

## Test/build signals

- The file has strong runtime observability through `trace_kvm_s390_*`, `VM_EVENT`, `VCPU_EVENT`, and `KVM_UV_EVENT` instrumentation spanning init, lifecycle, guest entry/exit, PV commands, and feature toggles.
- `module_init(kvm_s390_init)` / `module_exit(kvm_s390_exit)` plus `MODULE_ALIAS_MISCDEV(KVM_MINOR)` are build and integration signals that this file is the root of the s390 KVM module.
- Capability-reporting logic in `kvm_vm_ioctl_check_extension()` is a compatibility surface: mismatches here would break user-space feature negotiation even if the internal implementation still works.
- The volume of `-EINVAL`, `-EBUSY`, `-EOPNOTSUPP`, `-ENXIO`, `-EFAULT`, and `-EIO` returns provides an implicit behavioral contract for user space and callers.
- Compile-time and runtime guards such as `BUILD_BUG_ON`, facility checks, and config gates (`CONFIG_VFIO_PCI_ZDEV_KVM`, `CONFIG_KVM_S390_UCONTROL`) indicate that configuration-matrix coverage matters; this file has little direct self-test logic and relies on integration coverage.
