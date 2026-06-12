# Research: sources/linux/drivers/firmware/efi/libstub/loongarch-stub.h

## Purpose

This header declares the LoongArch-specific helper for deriving the kernel entry address from a relocated kernel image.

## Important APIs/Data Structures

- `kernel_entry_address(unsigned long kernel_addr, efi_loaded_image_t *image)` is the only declaration.
- It shares `efi_loaded_image_t` from EFI headers through including source files rather than declaring its own dependencies.

## Control Flow

There is no control flow in the header. It allows `loongarch-stub.c` to provide a strong implementation while `loongarch.c` provides a weak fallback used by related LoongArch EFI paths.

## Dependencies

It depends on the including C files to include EFI type definitions before use.

## Integration Points

The declaration connects image relocation code with final LoongArch boot code. It prevents mismatched prototypes between the strong and weak implementations.

## Risks

Because the header is tiny, the main risk is signature drift: a changed implementation prototype without updating this declaration would break builds or call ABI assumptions.

## Test/Build Signals

The build signal is successful LoongArch EFI stub compilation. Runtime behavior is covered by the corresponding `loongarch-stub.c` and `loongarch.c` boot path tests.
