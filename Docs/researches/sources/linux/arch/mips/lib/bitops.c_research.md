# Research: sources/linux/arch/mips/lib/bitops.c

## Purpose
- Supplies fallback atomic-ish bit operations for MIPS by disabling local IRQs around word updates when faster LL/SC or arch-specific implementations are unavailable.

## Important APIs/Data Structures
- Exported helpers are `__mips_set_bit()`, `__mips_clear_bit()`, `__mips_change_bit()`, `__mips_test_and_set_bit_lock()`, `__mips_test_and_clear_bit()`, `__mips_test_and_change_bit()`, and `__mips_xor_is_negative_byte()`.

## Control Flow
- Each routine computes the target word and bit mask, disables local IRQs, performs a simple load/modify/store sequence, and restores the previous IRQ state.
- Test-and-* variants return the prior bit state, while `__mips_xor_is_negative_byte()` returns whether bit 7 of the pre-XOR byte was set.

## Dependencies
- Depends on generic bit macros, raw local IRQ save/restore, and symbol export support.

## Integration Points
- Used as the fallback implementation behind higher-level bitops APIs when the compiler or configuration cannot use a more specialized primitive.

## Risks
- The operations are only locally atomic with interrupts masked on the current CPU; misuse in contexts expecting stronger SMP atomicity would be wrong.
- Because these are common helpers, even a tiny semantic change would ripple into locking and bitmap code across the kernel.

## Test/Build Signals
- The main signal is correct behavior of generic bitops users on configurations that select these fallbacks.
- There are no file-local tests.
