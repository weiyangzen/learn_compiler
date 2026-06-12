# Research: sources/linux/arch/x86/kvm/vmx/tdx_arch.h

## Purpose
Defines architectural constants and packed data layouts for KVM’s TDX SEAMCALL interface: field-ID encodings, TD/TDVPS class numbers, TD parameter layout, SEPT state decoding, and metadata identifiers.

## Important APIs/Data Structures
- Field encoding macros: `BUILD_TDX_FIELD()`, `BUILD_TDX_FIELD_NON_ARCH()`, `TDCS_EXEC()`, `TDVPS_VMCS()`, `TDVPS_STATE_NON_ARCH()`, `TDVPS_MANAGEMENT()`.
- Enumerations for execution-control fields, guest state details, guest management fields, and SEPT entry states.
- `struct tdx_cpuid_value` and `struct td_params`: packed SEAMCALL input structures, with `td_params` explicitly aligned to 1024 bytes for `TDH_MNG_INIT`.
- Helpers `tdx_vcpu_state_details_intr_pending()`, `tdx_get_sept_level()`, and `tdx_get_sept_state()`.

## Control Flow
- The header mainly supplies encoding/decoding logic used by runtime code:
  - field macros assemble 64-bit TDX field IDs,
  - GPAW/TSC conversion macros shape TD parameter construction,
  - SEPT helpers decode returned state from SEAMCALL metadata.

## Dependencies
- Only `linux/types.h` and normal kernel bit macros are required.

## Integration Points
- Used heavily by `tdx.h` accessors and `tdx.c` when constructing `td_params`, interpreting metadata, decoding SEPT state, and validating interrupt-pending state.
- `TD_MD_FIELD_ID_CPUID_VALUES` is the basis for TDX metadata CPUID reads in vCPU ioctl paths.

## Risks
- `struct td_params` is an interface contract with the TDX module; packing/alignment drift would be catastrophic.
- Field-ID constants are semantic ABI between KVM and the module, so incorrect class or field numbering breaks SEAMCALLs silently or fatally.

## Test/Build Signals
- Build-time confidence comes from packed/aligned declarations and wide reuse across TDX code.
- Runtime validation appears indirectly when SEAMCALLs succeed or fail with operand-invalid errors during TD initialization.
