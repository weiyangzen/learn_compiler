# Research: sources/linux/arch/sh/kernel/io.c

## Purpose
Implements generic SH memory-mapped I/O memcpy/memset helpers.

## Important APIs/Data Structures
- Key functions: `memcpy_fromio()`, `memcpy_toio()`, `memset_io()`
- Exported symbols: `memcpy_fromio`, `memcpy_toio`, `memset_io`

## Control Flow
memcpy_fromio(), memcpy_toio(), and memset_io() iterate over IO memory regions with the proper access primitives rather than normal cached memory operations.

## Dependencies
- Included headers indicate dependencies on `linux/module.h`, `linux/pci.h`, `asm/machvec.h`, `asm/io.h`.

## Integration Points
These exported helpers are reused across drivers and core code needing architecture-correct access to MMIO windows. The implementation relies on asm/io.h and the selected machvec access semantics.

## Risks
These APIs are foundational. Any access-width or ordering bug will show up across unrelated drivers as subtle MMIO corruption.

## Test/Build Signals
- Build signals are the three EXPORT_SYMBOL entries. Runtime signals are correct device register or framebuffer transfers on drivers that rely on these helpers.
- The file also exposes exported symbols that should appear in the built kernel/module symbol table.
