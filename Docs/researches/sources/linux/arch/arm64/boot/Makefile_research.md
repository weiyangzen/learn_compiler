# Research: sources/linux/arch/arm64/boot/Makefile

## Purpose
This file defines how the arm64 boot directory turns `vmlinux` into concrete deployable kernel images. It is the format-conversion and compression layer between the linked ELF image and distributable `Image`, compressed images, FIT images, and EFI zboot payloads.

## Important APIs/Data Structures
Key interfaces are `OBJCOPYFLAGS_Image`, the `targets` list, and pattern rules for `Image`, `Image.gz`, `Image.xz`, `Image.zst`, `image.fit`, and other compressed variants. The `EFI_ZBOOT_*` variables are the main data structures exported into `drivers/firmware/efi/libstub/Makefile.zboot` so the generic EFI zboot logic can wrap the arm64 payload correctly.

## Control Flow
Kbuild reaches this file when the arch-level Makefile requests a boot artifact. `$(obj)/Image` is produced first from `vmlinux` using `objcopy`, compressed variants are derived from that raw binary through the corresponding `if_changed` helpers, and `image.fit` additionally depends on the DTS-generated `dtbs-list`. EFI zboot support is not implemented inline; instead, the file sets arm64-specific parameters and then includes the shared EFI zboot Makefile to extend the target set.

## Dependencies
It depends on a fully linked `vmlinux`, the standard compression helpers defined by the kernel build system, `dtbs-list` from the DTS subtree for FIT generation, and the shared EFI stub build logic. The `NM` lookup for `_kernel_codesize` is an implicit dependency when EFI zboot symbols are injected.

## Integration Points
The file integrates the architecture-level target selection from `arch/arm64/Makefile` with the generic Kbuild command templates such as `objcopy`, `gzip`, `zstd`, `fit`, and EFI zboot packaging. It is also the bridge that makes DTS outputs matter to boot packaging, because FIT images will not build without the DTS-side manifest.

## Risks
Boot artifacts are format-sensitive, so changing strip flags, compression rules, or EFI parameters can create images that look valid to Kbuild but are rejected by firmware, bootloaders, or decompression stubs. FIT generation is also easy to break indirectly by forgetting that it depends on a consistent DTB inventory.

## Test/Build Signals
The clearest signals are the presence of `arch/arm64/boot/Image`, the requested compressed images, and `arch/arm64/boot/image.fit` after `make`. Verbose builds should show `objcopy`, compressor, and `fit` commands in that order, while EFI zboot builds should resolve `_kernel_codesize` through `nm` without symbol lookup failures.
