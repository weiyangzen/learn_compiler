# Research: sources/linux/lib/raid6/loongarch_simd.c

## Purpose

Implements LoongArch LSX and LASX RAID6 P/Q syndrome generation and XOR syndrome updates.

## Important APIs and Data Structures

- Defines `raid6_lsx` and `raid6_lasx` `struct raid6_calls` when configured.
- Uses LSX `v*` and LASX `xv*` inline assembly with vector widths 16 and 32 bytes.

## Control Flow

- Generation loops initialize P/Q from the highest data disk, walk lower disks, update Q through byte shift/reduction by 0x1d, XOR in data, and store P/Q.
- XOR syndrome computes the changed data range, advances Q over unaffected left-side disks, then XORs computed P/Q deltas into existing syndromes.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `loongarch.h` for feature checks and FPU guards.

## Integration Points

- Referenced by `raid6_algos[]` for LoongArch.
- Priority is deliberately 0 so scalar algorithms remain candidates.

## Risks

- Vector code assumes LSX/LASX feature validity and correct FPU state handling.
- The priority comment warns future cores might make SIMD slower than scalar; policy changes need benchmarking.

## Test and Build Signals

- Build signal is LSX/LASX assembler support.
- Runtime signal is valid callbacks matching `cpu_has_lsx/lasx` and RAID6 parity correctness.
