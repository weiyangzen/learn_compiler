# Research: sources/linux/arch/x86/include/asm/page_32.h

## Purpose
Implements the 32-bit-specific low-level page helpers that back `asm/page.h` on x86-32.

## Important APIs/Data Structures
- `__phys_addr_nodebug()`, `__phys_addr()`, `__phys_addr_symbol()`, and `__phys_reloc_hide()` define 32-bit physical-address derivation.
- `clear_page()` and `copy_page()` provide the simple page-sized memset/memcpy helpers.

## Control Flow
- Physical-address translation is either a plain `PAGE_OFFSET` subtraction or a debug-checked external helper depending on `CONFIG_DEBUG_VIRTUAL`.
- Page clearing and copying intentionally do no exception handling and simply operate over `PAGE_SIZE` bytes.

## Dependencies
- Depends on `asm/page_32_types.h` and `linux/string.h`.

## Integration Points
- Included by the generic x86 `page.h` layer for 32-bit kernels and thereby used by broad MM, allocation, and low-level memory-copy code.

## Risks
- The helpers assume the standard 32-bit kernel virtual mapping above `PAGE_OFFSET`; misuse on non-kernel or remapped addresses would be invalid.
- Switching between debug and non-debug physical translation changes how aggressively bad addresses are detected.

## Test/Build Signals
- The key build signal is `CONFIG_DEBUG_VIRTUAL`.
- Because the surface is small and heavily reused, general 32-bit MM sanity is the effective validation path.
