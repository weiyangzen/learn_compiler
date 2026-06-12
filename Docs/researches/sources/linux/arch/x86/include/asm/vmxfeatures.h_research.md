# Research: sources/linux/arch/x86/include/asm/vmxfeatures.h

## Purpose
This header defines the normalized `VMX_FEATURE_*` bit numbers used to represent Intel VMX capabilities across multiple 32-bit words of feature storage.

## Important APIs/data structures
- `NVMXINTS` states that the VMX feature bitmap spans 5 32-bit words.
- `VMX_FEATURE_*` macros assign bit numbers for pin-based controls, EPT/VPID features, APIC virtualization, VM functions, primary execution controls, secondary execution controls, and tertiary controls.
- Some macros carry quoted strings in comments, documenting which names should appear in `/proc/cpuinfo`.

## Control flow
There is no executable logic. The bit-number scheme is consumed by other headers, especially `vmx.h`, which derives per-VMCS control bits by masking these feature numbers down to the low five bits.

## Dependencies
- This header is self-contained.
- It assumes consumers understand the word-and-bit numbering scheme and interpret the comments for user-visible feature names.

## Integration points
- `vmx.h` uses these feature numbers heavily through `VMCS_CONTROL_BIT()` and `VMFUNC_CONTROL_BIT()`.
- CPU feature reporting code can use the comment annotations to decide which capabilities surface in `/proc/cpuinfo`.
- VMX capability discovery code maps hardware support into this bitmap representation.

## Risks
- Renumbering any bit would break every dependent control macro in `vmx.h`.
- The file mixes architectural grouping with presentation metadata in comments, so edits need to preserve both semantic numbering and user-visible naming expectations.

## Test/build signals
- Build signal: consumers such as `vmx.h` should continue to derive correct control-bit masks from these enumerations.
- Runtime signal: VMX capability reporting and control construction should align with the hardware capabilities discovered on Intel virtualization-capable CPUs.
