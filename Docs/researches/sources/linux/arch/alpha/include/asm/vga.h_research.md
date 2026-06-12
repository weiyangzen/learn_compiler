# Research: sources/linux/arch/alpha/include/asm/vga.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `vga.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `scr_writew, scr_readw, scr_memsetw`.
- Important macros/constants: `_LINUX_ASM_VGA_H_, VT_BUF_HAVE_RW, VT_BUF_HAVE_MEMSETW, VT_BUF_HAVE_MEMCPYW, VT_BUF_HAVE_MEMMOVEW, vga_readb, vga_writeb, VGA_MAP_MEM`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `scr_writew, scr_readw, scr_memsetw` and the logic expands at compile time.
- Macro definitions such as `_LINUX_ASM_VGA_H_, VT_BUF_HAVE_RW, VT_BUF_HAVE_MEMSETW, VT_BUF_HAVE_MEMCPYW` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm/io.h`.
- Includes `linux/ioport.h`.
- Includes `linux/pci.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_LINUX_ASM_VGA_H_, VT_BUF_HAVE_RW, VT_BUF_HAVE_MEMSETW`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
