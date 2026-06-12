# Research: sources/linux/arch/m68k/include/asm/div64.h

## Purpose
This header provides the m68k implementation of `do_div()` when the CPU supports the required division instructions, otherwise delegating to the generic helper.

## Important APIs/Data Structures
The central API is the `do_div(n, base)` macro. It mutates a 64-bit dividend in place and returns the remainder. It also defines `__div64_32` to suppress generation of an unused generic helper when the local implementation is active.

## Control Flow
When `CONFIG_CPU_HAS_NO_MULDIV64` is set, the file simply includes `asm-generic/div64.h`. Otherwise, `do_div()` splits the 64-bit input into two 32-bit halves, conditionally divides the upper word first, then executes `divu.l` on the combined state and writes the quotient back into `n`.

## Dependencies
It depends on `linux/types.h` in the local implementation and on CPU support for the specific `divul.l`/`divu.l` instruction sequence.

## Integration Points
The macro integrates with generic kernel math code and any subsystem that performs 64-bit division on m68k.

## Risks
Because `do_div()` is a macro with side effects, misuse in expressions can be confusing. It is also tightly coupled to CPU instruction availability, which is why the generic fallback gate matters.

## Test/Build Signals
Signals are successful compilation of 64-bit arithmetic users and correct quotient/remainder behavior in generic div64 tests or runtime code paths.
