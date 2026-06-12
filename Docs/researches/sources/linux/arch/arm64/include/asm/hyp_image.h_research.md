# Research: sources/linux/arch/arm64/include/asm/hyp_image.h

## Purpose
Defines the symbol and section naming rules used to separate KVM nVHE hypervisor code from the host kernel image.

## Important APIs/Data Structures
- Important macros/constants: `__ARM64_HYP_IMAGE_H__`, `__HYP_CONCAT`, `HYP_CONCAT`, `kvm_nvhe_sym`, `HYP_SECTION_NAME`, `HYP_SECTION_SYMBOL_NAME`, `BEGIN_HYP_SECTION`, `END_HYP_SECTION`, `HYP_SECTION`, `KVM_NVHE_ALIAS`, ....

## Control Flow
The header is macro-driven. In linker-script mode it prefixes sections with `.hyp`, creates section-base symbols, and emits alias helpers so hyp code can reference kernel or hyp symbols in a controlled namespace.

## Dependencies
- Direct header dependencies are minimal; most value is in local constants or declarations.

## Integration Points
Used by KVM nVHE build and link steps, particularly linker scripts and relocation generation.

## Risks
Namespace or section-name drift here breaks the isolation and relocation assumptions of the nVHE image.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
