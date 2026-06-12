# Research: sources/linux/arch/x86/kvm/vmx/nested.h

## Purpose

This header is the public contract for KVM's nested VMX support in the VMX backend. It exposes the lifecycle hooks used by the rest of the VMX implementation to enter and leave nested non-root mode, manage VMCS12 state, emulate nested VMX MSRs, decode VMX instruction memory operands, and initialize or tear down nested-VMX hardware support. It also concentrates a large set of inline capability predicates and accessors so callers can reason about VMCS12 fields and nested capability MSRs without duplicating bit-level logic.

## Important APIs and Data Structures

- `enum nvmx_vmentry_status` defines the four outcomes of nested entry preparation: successful nested entry, VMFail consistency failure, VMExit-style consistency failure, and an internal KVM error.
- Lifecycle and setup entry points:
  - `vmx_leave_nested(struct kvm_vcpu *vcpu)`
  - `nested_vmx_setup_ctls_msrs(struct vmcs_config *vmcs_conf, u32 ept_caps)`
  - `nested_vmx_hardware_setup(int (*exit_handlers[])(struct kvm_vcpu *))`
  - `nested_vmx_hardware_unsetup(void)`
  - `nested_vmx_free_vcpu(struct kvm_vcpu *vcpu)`
- Nested execution and exit APIs:
  - `nested_vmx_enter_non_root_mode(struct kvm_vcpu *vcpu, bool from_vmentry)`
  - `nested_vmx_reflect_vmexit(struct kvm_vcpu *vcpu)`
  - `__nested_vmx_vmexit(...)`
  - Inline wrapper `nested_vmx_vmexit(...)`, which derives `VM_EXIT_INSTRUCTION_LEN` unless the exit was a failed VM-entry or an emulation failure.
- VMCS access helpers:
  - `get_vmcs12()` and `get_shadow_vmcs12()` return cached in-memory VMCS12 and shadow VMCS12 copies and assert correct lifetime/locking assumptions.
  - `vmx_has_valid_vmcs12()` checks whether nested state currently has either a standard VMCS12 pointer or a Hyper-V enlightened VMCS pointer.
- Nested capability and state helpers:
  - `nested_get_vpid02()`, `nested_ept_get_eptp()`, `nested_ept_ad_enabled()`
  - `nested_read_cr0()` and `nested_read_cr4()` synthesize what L2 should observe by combining guest values with guest/host masks and read shadows.
  - The `nested_cpu_has*()` family centralizes decoding of pin-based, primary, and secondary execution control bits from `struct vmcs12`.
  - Validation helpers `fixed_bits_valid()`, `nested_guest_cr0_valid()`, `nested_host_cr0_valid()`, and `nested_cr4_valid()` validate CR0/CR4 against nested VMX fixed-bit MSRs.
- Declared external integration point: `extern struct kvm_x86_nested_ops vmx_nested_ops`.

Key data structures referenced by the header are `struct kvm_vcpu`, `struct vcpu_vmx`, `struct vmcs12`, `struct vmcs_config`, and `struct nested_vmx_msrs`. The header itself does not define these types, but it assumes nested VMX state is cached under `to_vmx(vcpu)->nested`.

## Control Flow

The header encodes a high-level nested-VMX state machine through its API surface:

- Setup phase:
  - `nested_vmx_hardware_setup()` prepares hardware-facing nested VMX support and installs exit handlers.
  - `nested_vmx_setup_ctls_msrs()` derives the virtual VMX capability MSRs exposed to L1.
- vCPU lifetime:
  - `nested_vmx_free_vcpu()` and `vmx_leave_nested()` are cleanup/teardown hooks.
- Nested run path:
  - `nested_vmx_enter_non_root_mode()` transitions an L1 vCPU into L2 execution.
  - `nested_vmx_vmexit()` / `__nested_vmx_vmexit()` return control from L2 back to L1 with VM-exit metadata.
  - `nested_vmx_reflect_vmexit()` lets the VMX backend decide whether a hardware exit should be forwarded to L1 or handled by L0.
- State synchronization path:
  - `nested_sync_vmcs12_to_shadow()` propagates the software VMCS12 copy to the shadow/enlightened representation when needed.
  - `nested_vmx_check_restored_vmcs12()` validates restored nested state before re-entry.

Most inline helpers support this control flow by collapsing repeated bitfield decisions into single predicates. That is important because the backend frequently needs to answer questions like "does L1 expose EPT to L2?" or "should this CR value be legal while in VMX operation?" from hot paths.

## Dependencies

Direct includes show the header's dependency surface:

- `kvm_cache_regs.h` for register caching support.
- `hyperv.h` for enlightened VMCS / Hyper-V nested support helpers.
- `vmcs12.h` for the software VMCS12 layout and field constants.
- `vmx.h` for VMX backend state, helpers like `to_vmx()`, VMX exit constants, and VMCS accessors.

The inline functions also depend on:

- Locking and lifetime infrastructure such as `lockdep_assert_once()`, `lockdep_is_held()`, and `refcount_read()`.
- VMX field constants such as `CPU_BASED_*`, `SECONDARY_EXEC_*`, `PIN_BASED_*`, `VMX_MISC_*`, and `VMX_EPTP_AD_ENABLE_BIT`.
- Hyper-V helpers such as `nested_vmx_is_evmptr12_set()`.

## Integration Points

- The header is the bridge between generic x86 KVM nested interfaces and the VMX-specific implementation.
- `vmx_nested_ops` is the final handoff into KVM's nested-virtualization operations table.
- `nested_vmx_hardware_setup()` exposes the mechanism by which `nested.c` plugs VMX instruction handlers into the VMX exit-dispatch table.
- `vmx_set_vmx_msr()` and `vmx_get_vmx_msr()` connect nested VMX capability emulation to userspace state save/restore and MSR virtualization.
- `get_vmx_mem_address()` is a reusable decoder for VMX instruction operands and therefore integrates nested instruction emulation with the x86 emulator and guest memory access paths.

## Risks

- Many helpers assume the cached VMCS12 pointers are valid under either `vcpu->mutex` or a dead-VM lifetime condition. Misuse outside those invariants would corrupt nested state or race with userspace.
- The header exposes many "derived truth" helpers for controls and CR values. If any predicate diverges from Intel VMX semantics, nested entry checks and exit-reflection decisions in the `.c` file will drift in subtle ways.
- `nested_vmx_vmexit()` intentionally suppresses instruction length for failure cases; callers that bypass the wrapper and call `__nested_vmx_vmexit()` directly must provide a correct length.
- Hyper-V enlightened VMCS support is threaded through otherwise generic helpers such as `vmx_has_valid_vmcs12()`. Callers that only reason about classic VMCS12 pointers can miss valid enlightened state.

## Test/Build Signals

- The header uses `static inline` heavily, signaling that these helpers are expected in hot paths and should compile away into callers.
- Build-time dependency on Hyper-V support is visible through enlightened-VMCS-aware helpers; correctness varies with `CONFIG_KVM_HYPERV`.
- Lockdep assertions in `get_vmcs12()` and `get_shadow_vmcs12()` provide runtime debug signals for misuse.
- The `extern struct kvm_x86_nested_ops vmx_nested_ops` declaration shows this header participates in a larger ops-table registration model rather than standing alone.
- There are no explicit tests in this file; the strongest validation signals exposed here are compile-time inlining, lockdep checks, and the fact that the APIs are shaped around VM-entry/VM-exit state restoration, which are highly integration-sensitive paths.
