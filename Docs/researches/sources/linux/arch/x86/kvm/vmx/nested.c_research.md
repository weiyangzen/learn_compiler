# Research: sources/linux/arch/x86/kvm/vmx/nested.c

## Purpose

This file is the core implementation of nested Intel VMX in KVM's VMX backend. It emulates VMXON/VMXOFF and all major nested VMX instructions for an L1 guest hypervisor, validates and merges L1's VMCS12 with L0's constraints into VMCS02, enters L2, reflects or synthesizes VM-exits back to L1, manages nested EPT/VPID/MSR-bitmaps/shadow-VMCS state, supports Hyper-V enlightened VMCS, and exposes nested state save/restore hooks to userspace.

## Important APIs and Data Structures

- Global toggles and setup state:
  - `enable_shadow_vmcs` module parameter enables shadow-VMCS support when hardware permits it.
  - `warn_on_missed_cc` module parameter warns when hardware catches a consistency check KVM should have caught earlier.
  - `vmx_bitmap[]`, `vmx_vmread_bitmap`, `vmx_vmwrite_bitmap` hold shadow-VMCS access bitmaps.
  - `struct shadow_vmcs_field` maps VMCS encodings to `struct vmcs12` offsets.
- Instruction result helpers:
  - `nested_vmx_succeed()`, `nested_vmx_failInvalid()`, `nested_vmx_failValid()`, `nested_vmx_fail()` implement VMX instruction architectural flag/error semantics.
- VMCS and nested-state management:
  - `free_nested()`, `nested_vmx_free_vcpu()`, `vmx_leave_nested()`
  - `nested_release_vmcs12()`
  - `nested_sync_vmcs12_to_shadow()`
  - `nested_vmx_check_restored_vmcs12()`
  - `vmx_get_nested_state()` / `vmx_set_nested_state()`
- Nested entry/exit core:
  - `nested_vmx_enter_non_root_mode()`
  - `nested_vmx_run()`
  - `prepare_vmcs02_*()` and `prepare_vmcs02()`
  - `__nested_vmx_vmexit()`
  - `nested_vmx_restore_host_state()`
- VMX instruction emulation:
  - `handle_vmxon()`, `handle_vmxoff()`, `handle_vmclear()`, `handle_vmlaunch()`, `handle_vmresume()`, `handle_vmread()`, `handle_vmwrite()`, `handle_vmptrld()`, `handle_vmptrst()`, `handle_invept()`, `handle_invvpid()`, `handle_vmfunc()`
  - `get_vmx_mem_address()` decodes VMX instruction memory operands.
- Capability MSR virtualization:
  - `vmx_set_vmx_msr()`, `vmx_get_vmx_msr()`
  - `nested_vmx_setup_ctls_msrs()` plus the `nested_vmx_setup_*()` helpers synthesize the virtual VMX capability MSRs exposed to L1.
- Exit-routing logic:
  - `nested_vmx_check_io_bitmaps()`
  - `nested_vmx_exit_handled_io()`, `_msr()`, `_cr()`, `_encls()`, `_vmcs_access()`, `_mtf()`
  - `nested_vmx_l0_wants_exit()`, `nested_vmx_l1_wants_exit()`, `nested_vmx_reflect_vmexit()`
- Final backend integration:
  - `nested_vmx_hardware_setup()` installs exit handlers.
  - `struct kvm_x86_nested_ops vmx_nested_ops` registers nested-VMX operations with the generic x86 KVM layer.

Primary data structures used throughout are `struct vcpu_vmx`, `struct vmcs12`, `struct nested_vmx_msrs`, `struct loaded_vmcs`, `struct hv_enlightened_vmcs`, and KVM MMU and guest-memory mapping structures such as `struct kvm_host_map` and `struct gfn_to_hva_cache`.

## Control Flow

The file implements a full nested-VMX lifecycle:

### 1. Hardware and capability initialization

- `nested_vmx_hardware_setup()` initializes the set of supported VMCS12 fields, synthesizes nested capability MSRs, optionally allocates and initializes shadow-VMCS bitmaps, and wires nested instruction handlers into the VMX exit-handler table.
- `nested_vmx_hardware_unsetup()` frees bitmap pages when shadow VMCS support was enabled.

### 2. Entering VMX operation as L1

- `handle_vmxon()` enforces architectural prerequisites such as `CR4.VMXE`, CPL, fixed CR0/CR4 bits, feature-control MSR requirements, and VMXON-region revision checks.
- `enter_vmx_operation()` allocates VMCS02, VMCS12 caches, shadow VMCS state, the nested preemption timer, and nested VPID state, then marks nested VMX as active.

### 3. Loading and maintaining VMCS12 state

- `handle_vmptrld()` validates the VMCS pointer, reads VMCS12 from guest memory into `cached_vmcs12`, and sets it as current nested VMCS.
- `handle_vmread()` / `handle_vmwrite()` emulate L1's VMCS access instructions against either the current VMCS12, the shadow VMCS12, or the Hyper-V enlightened VMCS view.
- Shadow/enlightened synchronization is handled by:
  - `copy_shadow_to_vmcs12()`
  - `copy_vmcs12_to_shadow()`
  - `copy_enlightened_to_vmcs12()`
  - `copy_vmcs12_to_enlightened()`
  - `nested_sync_vmcs12_to_shadow()`

### 4. Nested VM entry from L1 to L2

- `nested_vmx_run()` is the front door for VMLAUNCH/VMRESUME.
- It performs permission checks, handles enlightened VMPTRLD, synchronizes VMCS12 from shadow/enlightened state, verifies launch-state rules, validates VM-execution, VM-entry, VM-exit, address-size, and host-state constraints, and marks nested run pending.
- `nested_vmx_enter_non_root_mode()` then:
  - snapshots pre-entry state that may need restoration,
  - switches from VMCS01 to VMCS02,
  - performs early VMCS02 setup,
  - maps APIC/MSR/posted-interrupt pages via `nested_get_vmcs12_pages()`,
  - performs late control checks and guest-state checks,
  - enters guest mode,
  - merges software model and VMCS12 into VMCS02 via `prepare_vmcs02()`,
  - loads VM-entry MSR lists,
  - requests deferred nested-state page mapping for restore flows,
  - starts the nested preemption timer if configured.
- Entry failure splits cleanly:
  - VMFail-style failures return directly to the emulated instruction path.
  - VMExit-style failures synthesize an L2-to-L1 VM-exit with failure metadata in VMCS12.
  - Internal mapping failures surface as `NVMX_VMENTRY_KVM_INTERNAL_ERROR`.

### 5. L2 execution and exit handling

- While L2 runs, `nested_vmx_reflect_vmexit()` decides whether a hardware exit should be handled by L0 or reflected to L1 based on VMCS12 controls and bitmaps.
- `__nested_vmx_vmexit()` implements the actual L2-to-L1 transition:
  - cancels nested preemption timing,
  - saves or synchronizes VMCS02 back into VMCS12,
  - prepares VM-exit metadata for L1,
  - switches back to VMCS01,
  - restores L1 host-facing state,
  - requests event reevaluation for pending interrupts/NMIs,
  - or, on hardware-caught early entry failure, converts the failure into a VMFail result and repairs KVM's software model with `nested_vmx_restore_host_state()`.

### 6. Tear-down and migration/restore

- `vmx_leave_nested()` forces an exit from L2 if necessary and then tears down nested state.
- `free_nested()` releases current VMCS state, shadow VMCS, cached VMCS12 buffers, mapped APIC/posted-interrupt pages, nested MMU roots, enlightened VMCS state, and VMCS02.
- `vmx_get_nested_state()` and `vmx_set_nested_state()` serialize and restore nested VMX state for migration/userspace control, including run-pending, MTF, SMM, preemption-timer deadline, VMCS12, and optional shadow/eVMCS state.

## Dependencies

This file depends directly on a broad slice of the VMX backend and x86 KVM infrastructure:

- Local VMX/KVM headers:
  - `x86.h`, `cpuid.h`, `mmu.h`, `nested.h`, `pmu.h`, `posted_intr.h`, `sgx.h`, `trace.h`, `vmx.h`, `smm.h`, `x86_ops.h`, `hyperv.h`
- Arch and kernel facilities:
  - debug-register, MSR, MMU-context, percpu, hrtimer, `module_param`, `BUILD_BUG_ON`, `WARN_ON_ONCE`, tracing, and page allocation APIs.

Key runtime dependencies visible in the code:

- Guest memory access and caching:
  - `kvm_vcpu_map*()`, `kvm_vcpu_read_guest*()`, `kvm_vcpu_write_guest*()`, `kvm_gfn_to_hva_cache_init()`
- MMU / nested EPT / VPID:
  - `kvm_init_mmu()`, `kvm_mmu_new_pgd()`, `kvm_mmu_reset_context()`, `kvm_mmu_free_roots()`, `vpid_sync_*()`
- VMCS manipulation:
  - `vmcs_read*()`, `vmcs_write*()`, `vmcs_load()`, `vmcs_clear()`, `alloc_vmcs()`, `alloc_loaded_vmcs()`
- Event and exception machinery:
  - `kvm_make_request()`, `kvm_queue_exception*()`, `kvm_inject_gp()`, `kvm_cpu_has_injectable_intr()`
- Hyper-V enlightened VMCS support behind `CONFIG_KVM_HYPERV`.

## Integration Points

- `nested_vmx_hardware_setup()` installs this file's instruction handlers into the VMX exit-dispatch table, making it the implementation behind nested VMX instruction exits.
- `vmx_nested_ops` integrates the file with generic KVM nested virtualization hooks:
  - leave nested mode
  - event detection
  - triple-fault handling
  - state get/set
  - nested-state page acquisition
  - dirty-log/PML reporting
  - optional Hyper-V operations
- `vmx_set_vmx_msr()` / `vmx_get_vmx_msr()` connect the implementation to userspace save/restore of virtual VMX capability MSRs.
- `vmx_get_nested_state()` / `vmx_set_nested_state()` are the user ABI bridge for nested VMX migration and snapshot restore.
- Tracing hooks such as `trace_kvm_nested_vmenter` and `trace_kvm_nested_vmexit_inject` provide observability for the nested entry/exit path.
- The file coordinates closely with the MMU, PMU, APICv, SGX, CET, x2APIC virtualization, and Hyper-V subsystems, so changes here propagate beyond a pure VMX-instruction emulator.

## Risks

- The file combines architectural VMX emulation, VMCS merging, MMU transitions, and userspace state restore in one implementation. Small semantic mistakes can surface as hard-to-debug nested entry failures, silent state corruption, or incorrect exit routing.
- Shadow VMCS and Hyper-V enlightened VMCS create multiple authoritative representations of VMCS12 state. The code relies on `dirty_vmcs12` and `need_vmcs12_to_shadow_sync`; missed synchronization would produce stale guest-visible state.
- Entry consistency checking is split between software checks and hardware catch-all behavior. The `warn_on_missed_cc` path explicitly acknowledges risk that KVM may miss a consistency check and rely on hardware VMFail.
- Migration/restore flows are materially different from normal VMLAUNCH/VMRESUME flows. `nested_vmx_enter_non_root_mode(..., false)` intentionally skips or defers work, which makes restore-only regressions plausible.
- Nested EPT, VPID, APICv, VMFUNC EPTP switching, CET, PMU MSRs, and posted interrupts all have feature-conditional paths. Cross-feature combinations are a significant correctness risk.
- Several failure paths intentionally suppress or reinterpret guest memory errors to mimic Intel semantics. That preserves architecture-visible behavior but can hide backing-memory issues until later.
- Cleanup depends on switching back to `vmcs01` before freeing nested state. A mismatch between software mode tracking and loaded VMCS state would be destructive.

## Test/Build Signals

- Build-time feature partitioning is explicit:
  - `CONFIG_KVM_HYPERV` gates enlightened VMCS paths.
  - `CONFIG_X86_64` changes shadow-field handling, CR8 logic, and control exposure.
  - `__init` on `nested_vmx_hardware_setup()` signals early initialization semantics.
- The file includes many debug/runtime signals:
  - `WARN_ON_ONCE`, `pr_debug_ratelimited`, `BUILD_BUG_ON`, `trace_kvm_nested_vmenter`, `trace_kvm_nested_vmexit_inject`
  - module parameters `enable_shadow_vmcs` and `warn_on_missed_cc`
- There are strong internal validation hooks even without explicit tests in this file:
  - control-field verification against synthesized capability MSRs
  - host/guest state validation before nested entry
  - restored-state validation in `nested_vmx_check_restored_vmcs12()`
  - runtime checks around list sizes, GPA alignment, PDPTR loading, and MSR entry legality
- Build and integration signals suggest this file is exercised mainly through KVM nested-VMX selftests, VMX instruction emulation, migration flows, and trace/debug instrumentation rather than standalone unit tests. Within the file itself, the visible evidence is defensive checking and trace coverage rather than dedicated test code.
