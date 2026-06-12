# Research: sources/linux/arch/alpha/include/asm/bitops.h

## Purpose
`bitops.h` implements Alpha atomic and non-atomic bit manipulation primitives, bit scans, population counts, and scheduler bitmap helpers used throughout the kernel.

## Important APIs/data structures
- Atomic bit mutators: `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`, `test_and_set_bit_lock`, `clear_bit_unlock`.
- Non-atomic variants: `arch___set_bit`, `arch___clear_bit`, `arch___change_bit`, `arch___test_and_*`.
- Search/count helpers: `ffz`, `__ffs`, `ffs`, `fls64`, `__fls`, `fls`, `__arch_hweight*`, `sched_find_first_bit`.
- Ordering helper: `xor_unlock_is_negative_byte`.
- Includes generic extensions for non-instrumented bitops, little-endian helpers, and ext2 atomic setbit support.

## Control flow
Atomic mutators use Alpha LL/SC loops over 32-bit words selected by `nr >> 5`, with SMP barriers inserted where lock/unlock semantics require them. Scan helpers either use EV67 population/cttz/ctlz instructions when configured or emulate scans with byte-compare and lookup-table logic. `sched_find_first_bit` fast-paths a fixed two-word scheduler bitmap.

## Dependencies
- `asm/compiler.h` and `asm/barrier.h`.
- Generic bitops support headers and, on non-EV67 paths, `__flsm1_tab` supplied elsewhere.
- Inclusion guard expects the file to be reached through `<linux/bitops.h>`.

## Integration points
- Backs generic kernel bit operations, locking bits, inode/ext2 bitmaps, and scheduler bitmap scans on Alpha.
- Closely coordinated with Alpha barrier and LL/SC semantics.

## Risks
- Mixed atomic and non-atomic variants put the burden on callers to choose the right primitive.
- Word selection is 32-bit-based even on a 64-bit architecture, which is correct for this implementation but easy to misuse conceptually.
- Performance and correctness vary by CPU generation due to EV67-specific instruction fast paths.

## Test/build signals
- Extensive kernel-wide use means build coverage is broad.
- Runtime confidence comes from lock-bit users, filesystem bitmaps, and scheduler behavior under SMP load.
