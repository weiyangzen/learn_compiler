# Research: sources/linux/lib/raid6/avx2.c

## Purpose

Implements x86 AVX2 RAID6 P/Q syndrome generation and read-modify-write XOR syndrome updates.

## Important APIs and Data Structures

- Defines `raid6_avx2_constants`, `raid6_have_avx2()`, and `raid6_avx2x{1,2,4}` `struct raid6_calls` variants.
- Uses YMM inline assembly for GF multiply-by-2 reduction and parity accumulation.

## Control Flow

- Generation initializes P and Q from the highest data disk, walks remaining data disks downward, updates Q by multiplying by x in GF(2^8), XORs in data, and stores P/Q with non-temporal stores.
- XOR syndrome starts at a changed range, recomputes the affected contribution, applies left-side Q advancement, and XORs into existing P/Q.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `x86.h`, AVX/AVX2 CPU features, and `kernel_fpu_begin/end()`.

## Integration Points

- Referenced by `raid6_algos[]` on x86.
- Works with recovery code because `raid6_call.gen_syndrome` may point here during delta computation.

## Risks

- AVX2 state use requires both CPU support and kernel FPU bracketing.
- Loop strides require byte counts aligned to the vector/unroll size supplied by RAID6 callers.
- Inline assembly register choices differ between x86_64 and 32-bit variants.

## Test and Build Signals

- Build signal is x86 AVX2 assembly compilation.
- Runtime signal is algorithm selection logs and RAID6 self-tests or md parity checks passing.
