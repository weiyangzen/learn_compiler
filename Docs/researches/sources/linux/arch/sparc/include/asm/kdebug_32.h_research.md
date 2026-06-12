# Research: sources/linux/arch/sparc/include/asm/kdebug_32.h

## Purpose
Defines SPARC32 kernel debugger entry conventions, debugger vector layout, and die reasons.

## Important APIs/Data Structures
- Breakpoint trap number `DEBUG_BP_TRAP`.
- `typedef unsigned int (*debugger_funct)(void)`.
- `struct kernel_debug` describing debugger entry, trap hook, stolen pages, and synchronization callback.
- Global `linux_dbvec`, inline `sp_enter_debugger()`, macro `SP_ENTER_DEBUGGER`, and `enum die_val`.

## Control Flow
Boot passes a debugger vector, which the kernel stores in `linux_dbvec`. When code invokes `SP_ENTER_DEBUGGER`, it validates the vector and jumps into the debugger entry point. The `teach_debugger` callback exists so the kernel can resynchronize debugger state after remapping or trap-table changes.

## Dependencies
- Includes OpenPROM and virtual-address definitions.

## Integration Points
Early boot, low-level exception handling, and legacy external kernel debugger integration use this header.

## Risks
The interface assumes a debugger-owned memory structure and specific boot-time register passing, so stale or malformed vectors can crash instantly. The macro’s short cast-based validity test is also fragile.

## Test/Build Signals
Build signal is trap/debug code compiling. Runtime signals would be successful entry into an attached debugger and correct debugger resynchronization after MMU changes.
