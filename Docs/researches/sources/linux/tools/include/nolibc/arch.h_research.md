# Research: sources/linux/tools/include/nolibc/arch.h

## Purpose

`arch.h` is the architecture dispatcher for nolibc. It selects exactly one architecture-specific syscall/startup header based on compiler predefined target macros.

## Important APIs and Data Structures

This header does not define runtime functions itself. Its API is the include-time selection of `arch-x86.h`, `arch-arm.h`, `arch-arm64.h`, `arch-mips.h`, `arch-powerpc.h`, `arch-riscv.h`, `arch-s390.h`, `arch-loongarch.h`, `arch-sparc.h`, `arch-m68k.h`, or `arch-sh.h`.

## Control Flow

Preprocessor conditionals test target macros in priority order. A supported architecture includes the matching header; an unknown target stops compilation with `#error Unsupported Architecture`.

## Dependencies

The dependencies are the architecture leaf headers and the compiler's target-defined macros. The selected leaf must provide the `__nolibc_syscallN()` contract and any runtime `_start` glue.

## Integration Points

`nolibc.h`, `sys.h`, `stdio.h`, `stdlib.h`, `string.h`, and many syscall wrapper headers include `arch.h` so generic code can call architecture-specific syscall macros without knowing the target.

## Risks

Incorrect macro ordering can select the wrong architecture for compatibility targets. Adding a new architecture requires both this dispatch entry and a leaf header implementing the full syscall/startup contract.

## Test and Build Signals

Signals include cross-compiling nolibc examples for every supported target, ensuring unsupported targets fail clearly, and verifying that generic wrappers compile without direct architecture conditionals.
