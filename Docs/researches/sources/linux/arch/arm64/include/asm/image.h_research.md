# Research: sources/linux/arch/arm64/include/asm/image.h

## Purpose
Defines the arm64 kernel image header layout and helpers for decoding boot flags such as endianness, page size, and physical-base semantics.

## Important APIs/Data Structures
- Structs: `arm64_image_header`.
- Important macros/constants: `__ASM_IMAGE_H`, `ARM64_IMAGE_MAGIC`, `ARM64_IMAGE_FLAG_BE_SHIFT`, `ARM64_IMAGE_FLAG_PAGE_SIZE_SHIFT`, `ARM64_IMAGE_FLAG_PHYS_BASE_SHIFT`, `ARM64_IMAGE_FLAG_BE_MASK`, `ARM64_IMAGE_FLAG_PAGE_SIZE_MASK`, `ARM64_IMAGE_FLAG_PHYS_BASE_MASK`, `ARM64_IMAGE_FLAG_LE`, `ARM64_IMAGE_FLAG_BE`, ....

## Control Flow
There is no runtime algorithm beyond the field-extraction macro; consumers parse `struct arm64_image_header` and inspect bitfields mechanically.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.
- Supports assembly-specific inclusion paths, so callers must include it from the correct language context.

## Integration Points
Consumed by boot loaders, EFI stub code, and kernel-image parsing tools that need the architecture-specific image header contract.

## Risks
This is a stable boot ABI. Layout drift or wrong flag masks breaks external boot tooling, not just in-tree code.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target. It has split C/assembly inclusion paths, so one common failure mode is using it from the wrong compilation context.
