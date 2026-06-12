# Research: sources/linux/arch/arm64/include/asm/boot.h

## Purpose
Captures arm64 boot-protocol constraints for device-tree and kernel image alignment and maximum FDT size.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_BOOT_H`, `MIN_FDT_ALIGN`, `MAX_FDT_SIZE`, `MIN_KIMG_ALIGN`.

## Control Flow
This header is declarative only. Boot loaders, EFI code, and fixmap logic consume the constants rather than invoking functions here.

## Dependencies
- Direct header dependencies: `<linux/sizes.h>`.

## Integration Points
Other boot-path headers such as `fixmap.h` and `efi.h` use these constants to size temporary mappings and placement rules.

## Risks
Changing these constants without matching boot protocol support would break early boot long before normal diagnostics are available.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
