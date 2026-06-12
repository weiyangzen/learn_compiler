# Research: sources/linux/arch/x86/platform/efi/efi_stub_64.S

## Purpose
`efi_stub_64.S` is the x86_64 ABI conversion helper for calling EFI functions that use the firmware calling convention instead of the Linux kernel one.

## Important APIs/data structures
- `__efi_call`: assembly wrapper.
- `CALL_NOSPEC`: indirect-call mitigation macro used for the firmware entry.

## Control flow
The function saves the frame pointer, 16-byte aligns the stack, spills argument registers into the EFI-prescribed locations, rotates Linux arguments into EFI register order, and performs a speculation-safe indirect call to the firmware target before returning.

## Dependencies
It depends on x86_64 calling-convention details, linkage macros, and branch-speculation mitigation helpers.

## Integration points
Higher-level EFI runtime wrappers in `efi_64.c` reach firmware through this helper when using native 64-bit runtime calls.

## Risks
The main risk is ABI mismatch. A subtle register or stack-layout error would break every runtime service invocation.

## Test/build signals
There are no local logs; successful EFI runtime calls on 64-bit systems are the practical signal.
