# Research: sources/linux/lib/raid6/mmx.c

## Purpose

Provides 32-bit x86 MMX RAID6 syndrome generators.

## Important APIs and Data Structures

- Defines `raid6_mmx_constants`, `raid6_have_mmx()`, `raid6_mmx1_gen_syndrome()`, `raid6_mmx2_gen_syndrome()`, and `raid6_mmxx{1,2}`.
- Available only under `CONFIG_X86_32`.

## Control Flow

- The generators process 8 or 16 bytes per iteration, maintain P and Q in MMX registers, update Q via byte compare/shift/reduce by 0x1d, XOR in each data disk, and store P/Q.
- No XOR syndrome update is implemented for these templates.

## Dependencies

- Depends on `<linux/raid/pq.h>` for `struct raid6_calls`, `struct raid6_recov_calls`, GF tables, zero-page helpers, and selected function pointers.
- The algorithm is chosen by `algos.c` and then used by md/RAID6 code through `raid6_call`, `raid6_2data_recov`, and `raid6_datap_recov`.
- Depends on `x86.h`, MMX feature detection, and kernel FPU APIs.

## Integration Points

- Referenced by `raid6_algos[]` on 32-bit x86.
- Provides legacy fallback before SSE/AVX-capable implementations.

## Risks

- MMX state must be bracketed by FPU APIs.
- The lack of `xor_syndrome` means RMW optimization is unavailable with these generators.
- Only 32-bit x86 builds include this file's code.

## Test and Build Signals

- Build signal is successful 32-bit x86 MMX compilation.
- Runtime signal is selection only on MMX-capable systems and correct P/Q parity output.
