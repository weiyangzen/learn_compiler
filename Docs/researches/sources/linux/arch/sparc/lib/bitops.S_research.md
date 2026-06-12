# Research: sources/linux/arch/sparc/lib/bitops.S

## Purpose
SPARC64 atomic bit-operation backend implemented with `casx` retry loops.

## Important APIs/Data Structures
- Exported APIs: `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`, `set_bit`, `clear_bit`, and `change_bit`.
- Important data contract: the bit number is split into a word index and a bit mask (`nr >> 6`, `nr & 63`).

## Control Flow
Every helper computes the target 64-bit word and bit mask, loads the current word, derives the new word with `or`, `andn`, or `xor`, and retries the `casx` until it succeeds. The `test_and_*` variants additionally inspect the original word to return the previous bit value.

## Dependencies
Dependencies are `linux/export.h`, `linux/linkage.h`, `asm/asi.h`, `asm/backoff.h`, especially the backoff macros used between failed `casx` attempts. Build-visible context: `lib-$(CONFIG_SPARC64) += bitops.o`

## Integration Points
These routines satisfy the architecture bitops API used by generic bitmap, scheduler, and locking code on SPARC64.

## Risks
They assume 64-bit word granularity and exact mask/index math. Any change to the retry or return-value sequence would show up as subtle bitmap corruption under contention.

## Test/Build Signals
The source is 138 lines long and exposes 6 locally visible symbol(s). Observable implementation traits in the file are CAS retry loops. Successful assembly or compilation also depends on the include/macro contract staying consistent with neighboring SPARC library files.
