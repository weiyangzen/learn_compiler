# Research: sources/linux/arch/arm/boot/compressed/hyp-stub.S

## Purpose
Provides the decompressor-visible virtualization stub by re-exporting the shared ARM HYP stub implementation from the main kernel tree.

## Important APIs/Data Structures
It does not define new local APIs; instead it includes `../../kernel/hyp-stub.S`, which supplies helpers such as `__hyp_stub_install`, `__hyp_set_vectors`, and associated vector blocks when `CONFIG_ARM_VIRT_EXT` is enabled.

## Control Flow
There is no standalone control flow in this wrapper. The assembler includes the common HYP stub body at this location so that `head.S` can branch into it during early boot.

## Dependencies
Its only direct dependency is `../../kernel/hyp-stub.S`. Indirectly it relies on the same ARM exception-level and CP15/HYP register support expected by that shared stub code.

## Integration Points
The inclusion model keeps the compressed-boot build using the same HYP transition logic as the main ARM kernel instead of carrying a forked copy. `head.S` links against the imported symbols to switch between HYP and SVC safely before and after decompression.

## Risks
Because this is a pure include wrapper, interface drift in the shared stub file immediately affects the decompressor build. Any assumptions in `head.S` about symbol names or calling conventions must stay synchronized with the included implementation.

## Test/Build Signals
Build success is the main signal: the wrapper only works if the included shared stub assembles cleanly in the compressed-kernel configuration. Runtime success is indicated indirectly by boot paths that enter or leave HYP without trapping or hanging.
