# Research: sources/linux/tools/arch/x86/include/uapi/asm/vmx.h

## Purpose
`vmx.h` defines Intel VMX VM-exit reason constants, exit-reason flag bits, abort reason constants, and table initializer macros for diagnostics.

## Important APIs/Data Structures
- `EXIT_REASON_*` macros enumerate VMX exit reason numbers.
- `VMX_EXIT_REASONS_FAILED_VMENTRY` and `VMX_EXIT_REASONS_SGX_ENCLAVE_MODE` define high-bit flags.
- `VMX_EXIT_REASONS` expands to code/name initializer pairs.
- `VMX_EXIT_REASON_FLAGS` maps flag masks to names.
- `VMX_ABORT_*` constants describe VMX abort causes.

## Control Flow
There is no runtime control flow. Consumers expand macros into tables or compare numeric exit reasons reported by VMX/KVM.

## Dependencies
- Standalone UAPI header with VMX architecture-defined values.
- Semantically tied to Intel VMX and KVM nested virtualization reporting.

## Integration Points
- KVM and userspace VMM tooling use the constants to decode VM-exit reasons.
- Trace, debug, and test code can instantiate lookup tables from `VMX_EXIT_REASONS`.
- Nested VMX migration or diagnostics relies on stable numeric meanings.

## Risks
- Numeric changes break VM-exit decoding and can mislead VMM policy.
- The name table may lag newly defined exit constants unless updated.
- Flag bits must be masked separately from the low exit reason value.

## Test/Build Signals
- Compile tests should instantiate exit reason and flag tables from the macros.
- KVM VMX tests should compare observed exit reasons against expected constants.
- ABI checks should pin numeric values for existing exits.
