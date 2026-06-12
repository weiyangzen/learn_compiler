# Research: sources/icecream/tests/countermacro.c

## Purpose
This C source tests support for the predefined macro `__COUNTER__` during preprocessing and remote compilation.

## Important APIs/Data Structures
- Function `f()` with a preprocessor branch on `#if __COUNTER__ > 1`.

## Control Flow
- At preprocess time the compiler expands `__COUNTER__`.
- The compiled function returns `1` if the expansion is greater than `1`, otherwise `2`.

## Dependencies
- A compiler that supports `__COUNTER__`.

## Integration Points
- Useful in harnesses that compare local and remote preprocess/compile behavior.

## Risks
- `__COUNTER__` is compiler-specific rather than ISO C standard, so behavior may vary across toolchains.

## Test/Build Signals
- Successful compilation is already a signal that the macro is accepted.
- Output differences can reveal preprocessing discrepancies between execution paths.
