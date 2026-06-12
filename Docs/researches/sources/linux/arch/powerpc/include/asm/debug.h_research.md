# Research: sources/linux/arch/powerpc/include/asm/debug.h

## Purpose
Defines the lightweight debugger callback interface and breakpoint-management hooks used by PowerPC exception/debug code.

## Important APIs/data structures
The primary interface is the family of function pointers `__debugger`, `__debugger_ipi`, `__debugger_bpt`, `__debugger_sstep`, `__debugger_iabr_match`, `__debugger_break_match`, and `__debugger_fault_handler`. `DEBUGGER_BOILERPLATE` generates inline wrappers that return zero when no handler is installed. Breakpoint helpers `__set_breakpoint()`, `suspend_breakpoints()`, `restore_breakpoints()`, `ppc_breakpoint_available()`, and optionally `do_send_trap()` are also declared.

## Control flow
When debugger support is built, exception paths call the inline wrapper, which checks whether a handler pointer is non-NULL and dispatches if present. Without debugger support, all wrappers are stubbed to zero.

## Dependencies
Depends on `asm/hw_breakpoint.h` and config guards `CONFIG_DEBUGGER`, `CONFIG_KEXEC_CORE`, and `CONFIG_PPC_ADV_DEBUG_REGS`.

## Integration points
Used by low-level exception, trap, and breakpoint code, and by external debuggers or kexec paths that install the callback pointers.

## Risks
The interface is global and callback-driven. Incorrect handler installation can affect all debug exceptions, while stubbed builds silently suppress those hooks.

## Test/build signals
Build signals include both debugger-enabled and stub configurations compiling. Runtime confidence comes from breakpoint/single-step handling and trap delivery in debugger-capable kernels.
