# Research: sources/linux/arch/alpha/include/asm/word-at-a-time.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `word-at-a-time.h` for in-kernel consumers.

## Important APIs/Data Structures
- Key callable entry points: `has_zero, prep_zero_mask, find_zero`.
- Important data structures: `word_at_a_time`.
- Important macros/constants: `_ASM_WORD_AT_A_TIME_H, WORD_AT_A_TIME_CONSTANTS, create_zero_mask, zero_bytemask`.

## Control Flow
- Mostly header-driven control flow: callers enter through inline helpers such as `has_zero, prep_zero_mask, find_zero` and the logic expands at compile time.
- Macro definitions such as `_ASM_WORD_AT_A_TIME_H, WORD_AT_A_TIME_CONSTANTS, create_zero_mask, zero_bytemask` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Includes `asm/compiler.h`.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `_ASM_WORD_AT_A_TIME_H, WORD_AT_A_TIME_CONSTANTS, create_zero_mask`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
