# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/vmx.c

## Purpose
Provides x86 nested VMX and EPT helpers for KVM selftests, including VMX memory allocation, VMXON/VMCS preparation, EPT capability checks, enlightened VMCS enablement, and basic VMCS field initialization.

## Important APIs/Data Structures
- Global `enable_evmcs`, `current_evmcs`, and `current_vp_assist` coordinate Hyper-V enlightened VMCS state.
- `vcpu_enable_evmcs()` enables `KVM_CAP_HYPERV_ENLIGHTENED_VMCS` and validates version range.
- `vm_enable_ept()` initializes the stage-2 MMU with EPT PTE masks.
- `vcpu_alloc_vmx()` allocates VMXON, VMCS, MSR bitmap, shadow VMCS, VMREAD bitmap, VMWRITE bitmap, and optional EPTP metadata.
- `prepare_for_vmx_operation()` fixes CR0/CR4, enables VMXE, configures feature control, writes VMX revision, and executes VMXON.
- `load_vmcs()` clears and loads a VMCS and initializes a shadow VMCS.
- `prepare_vmcs()` calls control, host-state, and guest-state initializers.
- `kvm_cpu_has_ept()`, `ept_1g_pages_supported()`, and `prepare_virtualize_apic_accesses()` expose capability and APIC-access setup helpers.

## Control Flow
Host-side allocation creates all pages needed by guest-side nested VMX code. Guest-side VMX preparation normalizes control registers/MSRs, enters VMX root, loads the VMCS, and writes minimal control fields. If an EPTP GPA was recorded, VMCS control setup writes an EPT pointer with write-back memory type, 4-level walk, optional A/D bits, and secondary execution controls. Host and guest state are initialized largely from current guest state, with RIP/RSP supplied by the caller.

## Dependencies
Includes KVM utilities, x86 processor helpers, `vmx.h`, and MSR index definitions. Depends on VMX instructions, MSRs, VMCS field constants, page allocation/translation helpers, and TDP MMU initialization.

## Integration Points
Nested memstress uses `vcpu_alloc_vmx()`, `prepare_for_vmx_operation()`, `load_vmcs()`, `ept_1g_pages_supported()`, and `prepare_vmcs()`. Hyper-V helpers interact with the enlightened VMCS globals. Processor TDP code calls `vm_enable_ept()` when VMX is available.

## Risks
VMCS fields are minimal and intended for tests, not a full VMM. EPT is forced to 4 levels here, with a TODO for 5-level EPT. Misconfigured control MSRs or fixed CR0/CR4 bits can cause VMXON/VMLAUNCH failure. The EPTP GPA must be page-aligned and stripped of illegal bits.

## Test/Build Signals
Runtime assertions validate EPT support, eVMCS version range, legal EPTP bits, VMXON/VMCS load success, and expected nested exits in callers. Build requires VMX helper symbols and constants.
