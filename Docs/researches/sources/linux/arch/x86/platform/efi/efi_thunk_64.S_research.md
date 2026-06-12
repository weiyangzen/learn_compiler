# Research: sources/linux/arch/x86/platform/efi/efi_thunk_64.S

## Purpose
`efi_thunk_64.S` implements the mixed-mode thunk that lets a 64-bit kernel invoke 32-bit EFI runtime services after boot services have exited.

## Important APIs/data structures
- `__efi64_thunk`: main 64-to-32 bit transition entrypoint.
- `__efi64_thunk_ret_tramp`: return trampoline used to get back into 64-bit mode.
- `efi_mixed_mode_stack_pa`: physical low-memory stack pointer shared with C code.

## Control flow
The thunk saves state, switches to a 1:1-mapped low physical stack, copies stack arguments into a 32-bit frame, computes physical addresses for the return trampolines, performs a far return into 32-bit code segment space, and later returns through a 32-bit-to-64-bit trampoline that restores the original stack and registers.

## Dependencies
It depends on low-memory identity mappings set up by `efi_64.c`, x86 segment selectors like `__KERNEL32_CS`, and physical base calculations from `phys_base`.

## Integration points
`efi_64.c` uses this code for mixed-mode runtime services when firmware is 32-bit but the kernel is 64-bit.

## Risks
This is one of the most fragile files in the set: it crosses CPU modes, depends on identity mappings, and cannot tolerate stack or selector mistakes.

## Test/build signals
Practical validation is successful mixed-mode EFI runtime service use. Build linkage is conditional on `CONFIG_EFI_MIXED`.
