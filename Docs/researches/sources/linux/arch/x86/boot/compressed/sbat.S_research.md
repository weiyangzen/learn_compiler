# Research: sources/linux/arch/x86/boot/compressed/sbat.S

## Purpose
Embeds the Secure Boot Advanced Targeting (SBAT) payload into the compressed kernel image when EFI SBAT support is enabled.

## Important APIs/Data Structures
- The file creates a `.sbat` section and uses `.incbin CONFIG_EFI_SBAT_FILE` to copy the configured data blob verbatim.

## Control Flow
Assembly simply pushes the `.sbat` section, includes the external SBAT file contents, and pops the section again. There is no control flow at runtime; the linker later places the section according to `vmlinux.lds.S` and `header.S`.

## Dependencies
Depends entirely on the build-time `CONFIG_EFI_SBAT_FILE` path and on the linker script preserving the `.sbat` section.

## Integration Points
Consumed by the PE/EFI image layout in the compressed kernel so firmware or boot tooling can inspect revocation metadata. `header.S` and `vmlinux.lds.S` both have matching SBAT-aware paths.

## Risks
If the configured SBAT file is missing or malformed, the build fails or embeds unusable revocation data. There is no validation logic in this file itself.

## Test/Build Signals
Build signal is the presence of a populated `.sbat` section in the EFI-capable compressed image. Runtime signal is indirect through firmware Secure Boot policy accepting or rejecting the image.
