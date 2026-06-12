# Research: sources/linux/arch/mips/include/asm/sim.h

## Purpose
This header provides the `save_static_function` macro used to synthesize assembly entry stubs that preserve callee-saved registers before tail-jumping into a C-visible function body.

## Important APIs/Data Structures
The substantive API is the `save_static_function(symbol)` macro, emitted differently for `CONFIG_32BIT` and `CONFIG_64BIT`. It relies on stringification helpers `__str2` and `__str` and on register-offset constants such as `PT_R16` through `PT_R30` from `<asm/asm-offsets.h>`.

## Control Flow
Macro expansion emits a complete assembly function named `__<symbol>`. That stub writes callee-saved registers into the current stack frame at the `pt_regs` offsets, then jumps directly to `symbol`. Compile-time selection chooses `sw` stores in 32-bit builds and `sd` stores in 64-bit builds.

## Dependencies
The file depends on `<asm/asm-offsets.h>` for the saved-register offsets and on the assembler/toolchain accepting the inline assembly directives used to define text symbols, frame metadata, and stores. It also depends on the kernel stack/exception frame layout matching those offsets.

## Integration Points
Low-level MIPS entry code and exception/interrupt plumbing can use this macro to generate wrapper entry points around static functions without hand-writing near-identical save sequences. The generated `__symbol` naming convention indicates integration with assembly-level dispatch code that wants a stable externally visible stub.

## Risks
The macro is tightly coupled to the `pt_regs` layout and to MIPS calling convention details. If the frame layout changes without updating the saved offsets, the stub silently corrupts state. Because the implementation is inline assembly in a header, every consumer reproduces the exact text, so any bug is multiplied across all generated stubs.

## Test/Build Signals
Build signal: successful assembly of the generated wrapper text on both 32-bit and 64-bit configurations. Runtime confidence comes from exception or entry paths reaching the wrapped function with preserved callee-saved registers and without stack-frame corruption.
