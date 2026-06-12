# Research: sources/llvm-project/libc/src/setjmp/setjmp_impl.h

## Purpose
This header declares or supports `setjmp` inside LLVM libc, giving implementation files a private namespaced declaration that matches the public ABI contract.

## Important APIs/Data Structures
- Primary symbols: `setjmp`.
- Key data structures are `jmp_buf`/`__jmp_buf`, saved register slots, program counter, stack pointer, and optional saved signal mask metadata.
- Direct includes: `hdr/types/jmp_buf.h`, `src/__support/macros/config.h`, `src/__support/macros/properties/compiler.h`.

## Control Flow
- Control flow is nonlocal and target-specific: save register state on `setjmp`/`sigsetjmp`, restore register and stack/program-counter state on `longjmp`, and save/restore signal masks for sig variants.

## Dependencies
- Setjmp files depend on target `jmp_buf` layout, compiler attributes such as `returns_twice`/naked functions, inline assembly, and platform signal-mask support.
- Direct include surface: `hdr/types/jmp_buf.h`, `src/__support/macros/config.h`, `src/__support/macros/properties/compiler.h`.

## Integration Points
- Included by the corresponding source file and entrypoint declarations so `setjmp` remains aligned with LLVM libc namespace and public header wiring.

## Risks
- Prototype, include-guard, or namespace drift can break the link between public ABI declarations and private implementation files.
- Register layout and compiler attribute mistakes can corrupt control flow; sig variants also risk incorrect signal-mask preservation.
- Visible TODO/stub notes mark incomplete behavior that should be tracked in tests and documentation.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for setjmp.
- Tests should run per target architecture and validate first return, `longjmp` return-value normalization, callee-saved register restoration, and sigmask behavior.
