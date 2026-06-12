# Research: sources/linux/arch/x86/kvm/vmx/tdx.h

## Purpose
Defines the KVM-side TD and TD-vCPU state objects plus the inline accessor layer for reading and writing TDX TDVPS/TDCS fields through SEAMCALL wrappers.

## Important APIs/Data Structures
- `struct kvm_tdx`: extends `struct kvm` with HKID ownership, TD state, attributes/XFAM, TSC parameters, scratch page-add source, and SEPT-zap synchronization.
- `struct vcpu_tdx`: extends `struct kvm_vcpu` with VMX-compatible state, TDX module VP object, posted-interrupt list node, exit qualification cache, and MAP_GPA continuation state.
- `enum kvm_tdx_state`, `enum vcpu_tdx_state`: TD/VP lifecycle state machines.
- `td_tdcs_exec_read64()`: TDCS execution-control read helper.
- `TDX_BUILD_TDVPS_ACCESSORS(...)`: macro generating typed read/write/setbit/clearbit accessors for VMCS, management, and non-architectural state classes.
- Public hooks such as `tdx_hardware_setup()`, `tdx_interrupt_allowed()`, and `tdx_complete_emulated_msr()`.

## Control Flow
- The header’s main logic is the accessor layer: accessors validate field width at compile time with `tdvps_vmcs_check()`, invoke `tdh_vp_rd()` / `tdh_vp_wr()`, and route failures through `tdh_vp_rd_failed()` / `tdh_vp_wr_failed()`.
- Under `!CONFIG_KVM_INTEL_TDX`, the header collapses to inert stub structures and inline helpers so callers can compile without TDX support.

## Dependencies
- TDX field encoding and error definitions from `tdx_arch.h` and `tdx_errno.h`.
- `common.h` for the low-level `tdh_*` helpers when TDX is enabled.

## Integration Points
- Included broadly by VMX/TDX C files that need typed access to TD VMCS, management fields, or TD-level cached state.
- The structure layout is part of the `vt_x86_ops.vm_size` sizing decision in `tdx.c`.

## Risks
- Accessor macros hide SEAMCALLs inside inline code; misuse in hot paths can be easy.
- The compile-time field-width checks intentionally reject unsupported VMCS `_HIGH` encodings and width mismatches; any field-definition drift would break builds.
- Stub-mode structs are intentionally minimal, so callers must not access TDX-only fields outside `CONFIG_KVM_INTEL_TDX`.

## Test/Build Signals
- Strong build-time signals come from `BUILD_BUG_ON_MSG()` width checks and from any mismatch between callers and generated accessors.
- Runtime error surfacing happens through the failure-reporting helpers, which mark the VM bugged on unexpected SEAMCALL failures.
