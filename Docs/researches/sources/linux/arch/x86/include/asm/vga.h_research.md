# Research: sources/linux/arch/x86/include/asm/vga.h

## Purpose
This header provides x86-specific access helpers for VGA video RAM, including the special handling required when AMD memory encryption is enabled.

## Important APIs/data structures
- `VGA_MAP_MEM(x, s)` maps a physical VGA memory address into the kernel virtual-address space by converting with `phys_to_virt()` and optionally decrypting the backing pages.
- `vga_readb(x)` and `vga_writeb(x, y)` are direct byte access macros for VGA memory.
- `set_memory_decrypted(start, (s) >> PAGE_SHIFT)` is invoked conditionally when `CONFIG_AMD_MEM_ENCRYPT` is enabled.

## Control flow
`VGA_MAP_MEM` computes the virtual start address, checks whether AMD memory encryption support is enabled in the build, decrypts the covered page range if needed, and returns the usable virtual address. Byte reads and writes then use plain dereference semantics on that mapping.

## Dependencies
- Includes `asm/set_memory.h` for memory-encryption page attribute changes.
- Depends on `phys_to_virt()`, `PAGE_SHIFT`, and the `CONFIG_AMD_MEM_ENCRYPT` configuration path.

## Integration points
- Console, framebuffer, or legacy VGA code can use this header to access video RAM safely on encrypted-memory systems.
- The decryption hook ties VGA access into x86 memory-encryption management.

## Risks
- The header assumes direct physical-to-virtual recalculation is valid on PC-class x86 platforms.
- If callers pass an incorrect size, the decrypt range may be wrong, leading to inaccessible or improperly attributed video memory.
- Direct dereference macros offer no extra ordering or bounds checks; correctness depends on the caller’s mapping discipline.

## Test/build signals
- Build signal: VGA users compile against these macros without needing platform-specific out-of-line helpers.
- Runtime signal: text or framebuffer access through VGA memory should work on both normal and AMD memory-encrypted systems, with the latter relying on successful page decryption.
