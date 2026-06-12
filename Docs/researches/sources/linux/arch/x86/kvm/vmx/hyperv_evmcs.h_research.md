# Research: sources/linux/arch/x86/kvm/vmx/hyperv_evmcs.h

## Purpose
This header defines common eVMCS capabilities and lookup helpers shared between Hyper-V-on-KVM and KVM-on-Hyper-V use cases. It specifies which VMX controls eVMCS version 1 can represent, declares the field-translation table exported from `hyperv_evmcs.c`, and provides helpers for locating and reading enlightened VMCS fields.

## Important APIs/Data Structures
- `KVM_EVMCS_VERSION`: declares KVM's supported eVMCS version as `1`.
- Capability-mask macros:
  - `EVMCS1_SUPPORTED_PINCTRL`
  - `EVMCS1_SUPPORTED_EXEC_CTRL`
  - `EVMCS1_SUPPORTED_2NDEXEC`
  - `EVMCS1_SUPPORTED_3RDEXEC`
  - `EVMCS1_SUPPORTED_VMEXIT_CTRL`
  - `EVMCS1_SUPPORTED_VMENTRY_CTRL`
  - `EVMCS1_SUPPORTED_VMFUNC`
- `struct evmcs_field { u16 offset; u16 clean_field; }`: compact descriptor for mapping a VMCS field encoding to an eVMCS member offset plus the associated Hyper-V clean-field bucket.
- Extern declarations for `vmcs_field_to_evmcs_1[]` and `nr_evmcs_1_fields`.
- `evmcs_field_offset(...)`: converts a VMCS field encoding to an eVMCS offset and optionally returns the clean-field tag.
- `evmcs_read_any(...)`: convenience wrapper that reuses `vmcs12_read_any(...)` to read a field from `struct hv_enlightened_vmcs`.

## Control Flow
- `evmcs_field_offset(...)` computes an index with `ENC_TO_VMCS12_IDX(field)`, bounds-checks against `nr_evmcs_1_fields`, rejects holes where `offset == 0`, optionally writes back the clean-field, and returns either the usable offset or `-ENOENT`.
- `evmcs_read_any(...)` delegates directly to `vmcs12_read_any(...)`, relying on the caller to supply the exact field offset already resolved for the enlightened-VMCS layout.
- The supported-control macros are declarative masks rather than executable logic, but they drive the control-validation and control-filtering flow in `hyperv.c`.

## Dependencies
- Includes `<hyperv/hvhdk.h>`, `"capabilities.h"`, and `"vmcs12.h"`.
- Depends on Hyper-V ABI structures and clean-field definitions, VMX control-bit macros, `vmcs12_read_any(...)`, and `ENC_TO_VMCS12_IDX(...)`.
- Uses `-ENOENT`, so the including environment must make kernel error codes available through transitive includes.

## Integration Points
- Supplies the supported-control masks consumed by Hyper-V nested-VMX logic when filtering guest-visible MSRs and validating `vmcs12` controls.
- The lookup/read helpers allow generic VMCS-access code to work against `struct hv_enlightened_vmcs` without duplicating field-access logic.
- By including `"capabilities.h"`, the file aligns eVMCS constraints with the broader VMX capability vocabulary used by KVM.

## Risks
- The capability masks are a guest-visible contract; advertising a control here without complete backing field support would make nested Hyper-V unreliable.
- `offset == 0` is overloaded as a "hole" marker, which is convenient but subtle because zero is also the actual offset of `revision_id`; the comment makes clear that callers must not treat that member as a normal encoded field.
- The helper APIs rely on the encoding-to-index transform staying compatible with the table layout in `hyperv_evmcs.c`.
- Future eVMCS versions would require either parallel tables or version-aware logic beyond the current v1-only contract.

## Test/Build Signals
- Build signal: cross-file consistency between this header and `hyperv_evmcs.c` must hold, especially for exported arrays and Hyper-V structure members.
- Runtime signal: legal VMX control bits presented to Hyper-V nested guests should match these masks, and eVMCS field reads should succeed only for supported encodings.
- No file-local tests are present; correctness is exercised indirectly by nested Hyper-V/eVMCS enablement and VMCS field access.
