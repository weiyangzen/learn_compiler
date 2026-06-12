# Research: sources/linux/lib/raid6/recov_s390xc.c

## Purpose

Implements s390 RAID6 recovery using the `xc` instruction for 256-byte XOR blocks plus scalar GF lookups.

## Important APIs and Data Structures

- Defines helper `xor_block()` and recovery functions `raid6_2data_recov_s390xc()` and `raid6_datap_recov_s390xc()`.
- Exports `raid6_recov_s390xc` with priority 1.

## Control Flow

- Recovery first computes delta syndromes using the selected generator with failed pages zeroed.
- It then processes 256-byte blocks: uses `xc` to form P/Q deltas, applies scalar GF table lookups per byte, stores reconstructed data, and advances buffers.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on s390 inline assembly for `xc`.

## Integration Points

- Listed in `raid6_recov_algos[]` for s390.
- Pairs naturally with s390 syndrome generation but can use any selected `raid6_call.gen_syndrome()`.

## Risks

- The 256-byte block helper assumes compatible byte counts.
- Inline assembly memory operands must accurately describe the modified blocks.
- GF table loops are scalar and may dominate performance after fast XOR.

## Test and Build Signals

- Build signal is s390 assembly constraint compilation.
- Runtime signal is `s390xc` recovery selection and passing RAID6 recovery cases.
