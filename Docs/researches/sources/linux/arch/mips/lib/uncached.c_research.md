# Research: sources/linux/arch/mips/lib/uncached.c

## Purpose
- Runs a callback from an uncached address alias while also moving the stack into an uncached segment.

## Important APIs/Data Structures
- `run_uncached(void *func)` is the sole entry point and returns the callback's result.

## Control Flow
- The function inspects the current stack pointer and target function address, remaps each from cached segments to the corresponding uncached alias (CKSEG1 or uncached XKPHYS), and BUGs on unsupported address classes.
- Inline assembly saves the original stack pointer, switches to the uncached stack alias, calls the uncached function alias with `jalr`, restores the original stack, and returns the callee's result.

## Dependencies
- Depends on MIPS address-space macros, cache-segment conventions, and inline assembly calling conventions.
- Supports both 32-bit CKSEG and 64-bit XKPHYS cases.

## Integration Points
- Useful for low-level cache or MMIO-sensitive operations that must execute without cached aliases.

## Risks
- Executing from the wrong segment or switching the stack incorrectly can crash immediately, and the helper intentionally BUGs if called from an unsupported address space.

## Test/Build Signals
- Validation is successful execution of uncached-required routines without cache aliasing side effects.
