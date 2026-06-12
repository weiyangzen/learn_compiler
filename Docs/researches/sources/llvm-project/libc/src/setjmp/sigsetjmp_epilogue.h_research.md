# Research: sources/llvm-project/libc/src/setjmp/sigsetjmp_epilogue.h

## Purpose
This header declares or supports `sigsetjmp_epilogue` inside LLVM libc, giving implementation files a private namespaced declaration that matches the public ABI contract.

## Important APIs/Data Structures
- Primary symbols: `sigsetjmp_epilogue`.
- Key data structures are `jmp_buf`/`__jmp_buf`, saved register slots, program counter, stack pointer, and optional saved signal mask metadata.
- Direct includes: `hdr/types/sigjmp_buf.h`, `src/__support/common.h`.

## Control Flow
- This header has no runtime path; compile-time flow is include-guard entry, dependency inclusion, namespace entry, function declaration, and include-guard exit.

## Dependencies
- Setjmp files depend on target `jmp_buf` layout, compiler attributes such as `returns_twice`/naked functions, inline assembly, and platform signal-mask support.
- Direct include surface: `hdr/types/sigjmp_buf.h`, `src/__support/common.h`.

## Integration Points
- Included by the corresponding source file and entrypoint declarations so `sigsetjmp_epilogue` remains aligned with LLVM libc namespace and public header wiring.

## Risks
- Prototype, include-guard, or namespace drift can break the link between public ABI declarations and private implementation files.
- Register layout and compiler attribute mistakes can corrupt control flow; sig variants also risk incorrect signal-mask preservation.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for sigsetjmp_epilogue.
- Tests should run per target architecture and validate first return, `longjmp` return-value normalization, callee-saved register restoration, and sigmask behavior.
