# Research: sources/linux/arch/x86/kvm/vmx/vmx_onhyperv.h

## Purpose
`vmx_onhyperv.h` defines the inline abstraction layer that lets KVM manipulate Hyper-V's enlightened VMCS (eVMCS) as an alternative to executing native VMX VMREAD, VMWRITE, and VMPTRLD instructions. It also provides the feature-test hook that tells the rest of the VMX backend whether enlightened mode is active on the current system build and runtime configuration.

## Important APIs/Data Structures
The macro `current_evmcs` casts the per-CPU `current_vmcs` pointer to `struct hv_enlightened_vmcs *`, making the current VMCS backing storage look like the Hyper-V-defined layout.

`DECLARE_STATIC_KEY_FALSE(__kvm_is_using_evmcs)` and the inline wrapper `kvm_is_using_evmcs()` expose the runtime branch that selects enlightened mode. This is the central mode predicate used by the low-level VMCS accessors in other headers.

`get_evmcs_offset(unsigned long field, u16 *clean_field)` is the key translation helper. It delegates to `evmcs_field_offset(field, clean_field)` to map a standard VMCS field encoding to an offset within `struct hv_enlightened_vmcs`, then warns once if the field is unsupported. Its optional `clean_field` output identifies which Hyper-V clean-bit must be cleared after modifying that field.

The write helpers `evmcs_write64()`, `evmcs_write32()`, and `evmcs_write16()` compute the field offset, bail out if unsupported, store the value directly into the in-memory `current_evmcs` structure, and clear the corresponding bit in `current_evmcs->hv_clean_fields`. The read helpers `evmcs_read64()`, `evmcs_read32()`, and `evmcs_read16()` perform the inverse offset translation and then read directly from the in-memory eVMCS image.

`evmcs_load(u64 phys_addr)` is the mode-specific VMCS-load helper. Instead of executing `VMPTRLD`, it retrieves the current CPU's `hv_vp_assist_page`, optionally enables the direct hypercall nested-flush feature, records the physical address of the current nested VMCS in the assist page, and sets `enlighten_vmentry = 1`.

When `CONFIG_HYPERV` is disabled, the header supplies no-op or zero-return stubs for all of the above. That keeps the caller-side API stable regardless of configuration.

## Control Flow
The control flow centers on translating standard VMCS field identifiers into eVMCS memory offsets.

Every read or write helper first calls `get_evmcs_offset()`. If the lookup returns a negative offset, the helper exits early and either returns zero or performs no write. If the offset is valid, the helper accesses the field through pointer arithmetic on `current_evmcs`. Write paths additionally mark the relevant clean field dirty by clearing the associated bit in `hv_clean_fields`, ensuring Hyper-V knows the software image changed.

`evmcs_load()` follows a separate path for VMCS activation. It fetches the per-CPU assist page via `hv_get_vp_assist_page(smp_processor_id())`, asserts with `KVM_BUG_ON` if the page is unexpectedly absent, optionally enables `directhypercall` when the current eVMCS advertises `nested_flush_hypercall`, writes the current nested VMCS physical address, and sets the flag that requests enlightened VM-entry handling.

The compile-time `#if IS_ENABLED(CONFIG_HYPERV)` split determines whether the real implementation or inert stubs are compiled. That bifurcation is part of the API contract: callers can always invoke the helpers, but only Hyper-V-enabled kernels get meaningful behavior.

## Dependencies
The header depends on Hyper-V ABI types from `<hyperv/hvhdk.h>` and `<asm/mshyperv.h>`, on static key support from `<linux/jump_label.h>`, and on VMX-private structures from `capabilities.h`, `hyperv_evmcs.h`, and `vmcs12.h`.

It also depends on external symbols and helpers that are not defined here but are required by the inline code: `this_cpu_read(current_vmcs)`, `evmcs_field_offset()`, `hv_get_vp_assist_page()`, `smp_processor_id()`, `kvm_get_running_vcpu()`, and `KVM_BUG_ON`. The header therefore sits at a convergence point between VMX internals, Hyper-V paravirtual interfaces, and generic kernel per-CPU infrastructure.

## Integration Points
The primary integration point is with `vmx_ops.h`, which checks `kvm_is_using_evmcs()` before deciding whether `vmcs_read*()`, `vmcs_write*()`, or `vmcs_load()` should use native VMX instructions or the eVMCS memory-based path defined here.

The header also integrates with VMX initialization and nested-virtualization enablement logic through the shared static key `__kvm_is_using_evmcs` and through the exported declaration of `evmcs_sanitize_exec_ctrls()`, whose implementation lives in `vmx_onhyperv.c`.

At runtime, `evmcs_load()` integrates with Hyper-V's VP assist page contract by programming `current_nested_vmcs` and `enlighten_vmentry`, which is how KVM communicates nested-VMCS context to the host hypervisor.

## Risks
The largest risk is field-encoding drift. If standard VMCS field IDs evolve or Hyper-V's eVMCS layout changes without corresponding updates to `evmcs_field_offset()` and the supported-field metadata, these helpers will either warn and drop accesses or will target the wrong offsets.

Dirty-field tracking is another sensitive area. The write helpers must clear the correct bit in `hv_clean_fields`; failing to do so could leave Hyper-V believing a field is clean when software changed it, causing stale state to be consumed on nested VM-entry.

`evmcs_load()` assumes that eVMCS enablement already verified the presence of a valid VP assist page on every CPU. The `KVM_BUG_ON` guard makes the failure obvious, but if CPU hotplug or enablement sequencing regresses, nested virtualization under Hyper-V could fail hard rather than degrade gracefully.

## Test/Build Signals
The header's main build signals are configuration-driven. With `CONFIG_HYPERV` enabled, the real inline implementations must compile against Hyper-V headers and VMX internals. Without it, the stubbed API must still let all callers compile and link.

Runtime warning signals come from `WARN_ONCE` in `get_evmcs_offset()` for unsupported field accesses and `KVM_BUG_ON` in `evmcs_load()` for missing VP assist pages. A healthy enlightened-VMCS path should avoid both while correctly toggling `hv_clean_fields` and VP-assist-page state during nested VMCS accesses.
