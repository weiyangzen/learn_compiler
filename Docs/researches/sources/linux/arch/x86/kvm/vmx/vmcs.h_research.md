# Research: sources/linux/arch/x86/kvm/vmx/vmcs.h

## Purpose
Defines core VMCS-related helper structures and inline utilities shared across VMX code: loaded-VMCS bookkeeping, host-state caching, interrupt-info decoding, and VMCS field encoding helpers.

## Important APIs/Data Structures
- `struct vmcs_host_state`: cached host fields that mirror VMCS host-state values.
- `struct vmcs_controls_shadow`: shadow copies of frequently manipulated execution/entry/exit controls.
- `struct loaded_vmcs`: the central per-VMCS tracking object storing CPU residency, launch state, timers, MSR bitmap pointer, linked-list membership, and cached host/control state.
- Encoding helpers `VMCS12_IDX_TO_ENC`, `ENC_TO_VMCS12_IDX`, `vmcs_field_width()`, `vmcs_field_readonly()`, and `vmcs_field_index()`.
- Interrupt classification helpers such as `is_nmi()`, `is_page_fault()`, `is_external_intr()`, and `is_exception_with_error_code()`.

## Control Flow
- The file provides only inline logic:
  - VMCS12 index compression/expansion supports sparse lookup tables for nested VMX.
  - Interrupt helpers classify VM-exit interruption info fields.
  - Field helpers decode access width and read-only state directly from VMCS field encodings.

## Dependencies
- Kernel time/list/nospec utilities, `asm/vmx.h`, and VMX capability helpers from `capabilities.h`.

## Integration Points
- Shared by nested VMX (`vmcs12.h/.c`), VMX run/exit code, and VMCS management code across the VMX backend.
- `DECLARE_PER_CPU(struct vmcs *, current_vmcs)` ties the header to per-CPU VMCS residency tracking.

## Risks
- The compressed VMCS12 index scheme is simple but non-obvious; misuse would silently map fields to wrong offsets.
- Interrupt-info decoding helpers are foundational and widely assumed correct by exception/NMI handling code.

## Test/Build Signals
- Build-time signals come from pervasive inclusion and from enum/bitfield consistency with `asm/vmx.h`.
- Runtime validation is indirect through nested VMX field access, VM-exit decoding, and host-state caching behavior.
