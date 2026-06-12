# Research: sources/linux/arch/powerpc/include/asm/book3s/pgtable.h

## Purpose
Dispatcher header for Book3S page-table definitions. It gives callers one include path that resolves to the 32-bit or 64-bit Book3S pgtable contract.

## Important APIs/Data Structures
Its API surface is the inclusion of either `book3s/64/pgtable.h` or `book3s/32/pgtable.h` under `CONFIG_PPC64`.

## Control Flow
Compile-time configuration alone determines which backend header is exposed.

## Dependencies
Depends on the existence and compatibility of the PPC32/PPC64 Book3S pgtable backends.

## Integration Points
Used by common Book3S code and callers that want to remain agnostic to word size while still using the architecture page-table API.

## Risks
As with other dispatcher headers, the risk is hidden divergence between backends or callers making assumptions that only one backend satisfies.

## Test/Build Signals
Build signal is successful inclusion in both PPC32 and PPC64 Book3S builds. Runtime behavior comes entirely from the selected backend.
