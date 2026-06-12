# Research: sources/llvm-project/libc/src/setjmp/linux/CMakeLists.txt

## Purpose
This CMake file defines build targets and dependency edges for the setjmp subset so LLVM libc can compile the listed entrypoints and helper libraries in the right platform configuration.

## Important APIs/Data Structures
- Primary symbols: `sigsetjmp_epilogue`.
- Key data structures are `jmp_buf`/`__jmp_buf`, saved register slots, program counter, stack pointer, and optional saved signal mask metadata.

## Control Flow
- CMake reads the target declarations, associates sources and headers with entrypoint/helper libraries, and exposes dependencies to parent libc build files.

## Dependencies
- Setjmp files depend on target `jmp_buf` layout, compiler attributes such as `returns_twice`/naked functions, inline assembly, and platform signal-mask support.

## Integration Points
- Integrated by parent LLVM libc CMake files, which consume these targets when assembling libc entrypoint object libraries and platform-specific builds.

## Risks
- Register layout and compiler attribute mistakes can corrupt control flow; sig variants also risk incorrect signal-mask preservation.
- Negative syscall returns must be converted consistently to `libc_errno` or API-specific return values.

## Test/Build Signals
- Build should compile the CMake targets declared here and resolve all listed dependencies.
- Tests should run per target architecture and validate first return, `longjmp` return-value normalization, callee-saved register restoration, and sigmask behavior.
