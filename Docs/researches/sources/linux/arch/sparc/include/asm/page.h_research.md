# Research: sources/linux/arch/sparc/include/asm/page.h

## Purpose
Architecture wrapper selecting SPARC32 or SPARC64 page-size, address-translation, and page-type definitions.

## Important APIs/Data Structures
- Includes `page_64.h` or `page_32.h`.
- No local APIs.

## Control Flow
Compile-time dispatch selects the architecture-specific page contract.

## Dependencies
- Depends on target architecture width.

## Integration Points
All kernel MM code including `<asm/page.h>` reaches this wrapper first.

## Risks
Only selection correctness matters locally.

## Test/Build Signals
Build signal is successful inclusion on both SPARC variants.
