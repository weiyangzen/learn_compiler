# Research: sources/llvm-project/libc/src/setjmp/aarch64/sigsetjmp.cpp

## Purpose
This file provides `sigsetjmp` support for nonlocal control transfer, with architecture/platform-specific register and signal-mask handling where applicable.

## Important APIs/Data Structures
- Primary symbols: `sigsetjmp`.
- Key data structures are `jmp_buf`/`__jmp_buf`, saved register slots, program counter, stack pointer, and optional saved signal mask metadata.
- Direct includes: `src/setjmp/sigsetjmp.h`, `hdr/offsetof_macros.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/setjmp/setjmp_impl.h`, `src/setjmp/sigsetjmp_epilogue.h`.

## Control Flow
- Control flow is nonlocal and target-specific: save register state on `setjmp`/`sigsetjmp`, restore register and stack/program-counter state on `longjmp`, and save/restore signal masks for sig variants.

## Dependencies
- Setjmp files depend on target `jmp_buf` layout, compiler attributes such as `returns_twice`/naked functions, inline assembly, and platform signal-mask support.
- Direct include surface: `src/setjmp/sigsetjmp.h`, `hdr/offsetof_macros.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/setjmp/setjmp_impl.h`, `src/setjmp/sigsetjmp_epilogue.h`.

## Integration Points
- Integrated as part of the LLVM libc setjmp subsystem; public callers reach `sigsetjmp` through libc ABI headers while this source connects to internal support code.

## Risks
- Register layout and compiler attribute mistakes can corrupt control flow; sig variants also risk incorrect signal-mask preservation.

## Test/Build Signals
- Build should compile and link the matching LLVM libc entrypoint/header target for sigsetjmp.
- Tests should run per target architecture and validate first return, `longjmp` return-value normalization, callee-saved register restoration, and sigmask behavior.
