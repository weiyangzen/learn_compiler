# Research: sources/linux/arch/x86/kvm/vmx/tdx_errno.h

## Purpose
Defines the architectural TDX SEAMCALL status-code and operand-ID constants that KVM uses to classify recoverable, non-recoverable, busy, and operand-specific failures.

## Important APIs/Data Structures
- `TDX_SEAMCALL_STATUS_MASK`: isolates the status portion of returned `RAX`.
- Status constants such as `TDX_OPERAND_BUSY`, `TDX_INTERRUPTED_RESUMABLE`, `TDX_NON_RECOVERABLE_TD`, `TDX_FLUSHVP_NOT_DONE`, and `TDX_METADATA_FIELD_NOT_READABLE`.
- Operand IDs like `TDX_OPERAND_ID_RCX`, `TDX_OPERAND_ID_TDR`, `TDX_OPERAND_ID_SEPT`, and `TDX_OPERAND_ID_TD_EPOCH`.

## Control Flow
- No control flow exists here; the constants are consumed by `tdx.c` to decide whether to retry, return `-EINVAL`, leak resources, or bug the VM.

## Dependencies
- None beyond normal integer-macro support.

## Integration Points
- Used by `tdx_operand_busy()` and multiple TD/vCPU initialization, teardown, and metadata-read paths.
- Error decoding feeds userspace via `cmd->hw_error` for operand-invalid cases during TD initialization/finalization.

## Risks
- Misclassifying a status code changes retry and recovery behavior in safety-critical paths such as page removal, HKID release, and TD initialization.
- Operand IDs are exposed to operators/userspace as hints, so incorrect values reduce diagnosability.

## Test/Build Signals
- This header is effectively a constant table; build issues would only surface if consumers referenced removed names.
- Runtime signal quality depends on the surrounding error-handling code correctly masking and comparing returned SEAMCALL values.
