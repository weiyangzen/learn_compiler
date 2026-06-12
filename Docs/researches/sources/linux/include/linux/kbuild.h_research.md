# Research: sources/linux/include/linux/kbuild.h

## Purpose
`kbuild.h` provides assembly-output helper macros used by generated offset/header tooling in the kernel build.

## Important APIs and Data Structures
Macros include `DEFINE(sym, val)`, `BLANK()`, `OFFSET(sym, str, mem)`, and `COMMENT(x)`. They emit recognizable `.ascii` records into compiler output.

## Control Flow
Build-time C files use these macros to make the compiler calculate constants and structure offsets. Scripts parse the emitted `->` records from assembly output and convert them into generated headers.

## Dependencies
`OFFSET()` depends on `offsetof()` and named struct types in the including translation unit. The macros rely on inline assembly accepted by the compiler.

## Integration Points
Architecture and core generated-offset files use this header to communicate C layout information to assembly code and build scripts.

## Risks
Values must be compile-time immediate operands because `DEFINE()` uses an `"i"` constraint. Format changes would break parsers that consume the generated assembly markers.

## Test/Build Signals
The main signal is successful generation of asm offsets and related headers during kernel build. Cross-architecture builds validate that emitted assembly markers remain parseable.
