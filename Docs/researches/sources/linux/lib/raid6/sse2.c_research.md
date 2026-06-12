# Research: sources/linux/lib/raid6/sse2.c

## Purpose
This file implements x86 SSE2 RAID6 syndrome generation and XOR-syndrome update algorithms. It provides `sse2x1` and `sse2x2` on all x86 builds with SSE2 and adds `sse2x4` on x86_64.

## Important APIs/Data Structures
The exported descriptors are `raid6_sse2x1`, `raid6_sse2x2`, and, under `CONFIG_X86_64`, `raid6_sse2x4`. Each descriptor supplies `gen_syndrome`, `xor_syndrome`, `raid6_have_sse2()`, a name, and cache-hint flag. `raid6_sse_constants.x1d` is a 16-byte aligned vector constant containing the GF reduction polynomial byte `0x1d`.

## Control Flow
`raid6_have_sse2()` requires MMX, FXSR, XMM, and XMM2. Generation functions initialize P/Q vectors, iterate over the stripe bytes in 16, 32, or 64 byte chunks, walk data disks from highest to lowest, and implement GF doubling with `pcmpgtb`, `paddb`, `pand`, and `pxor`. XOR-syndrome functions start from `stop`, compute the effect of the modified data range, continue Q advancement for the left side of the stripe, and XOR the result into existing P/Q.

## Dependencies
The file depends on `<linux/raid/pq.h>`, `x86.h`, SSE2 inline assembly, FPU context management, non-temporal stores, and cache prefetch support. The x4 variant depends on the larger XMM register file available on x86_64.

## Integration Points
These backends plug into the RAID6 algorithm table and support both full syndrome generation and partial syndrome updates. They are also built into the userspace RAID6 test library on x86.

## Risks
The assembly assumes buffer alignment appropriate for `movdqa`. The unroll variants have duplicated logic, so correctness fixes must be propagated consistently. XOR-syndrome has separate right-side and left-side paths, making off-by-one errors around `start` and `stop` high impact. Non-temporal stores require `sfence` ordering at the end of each operation.

## Test/Build Signals
The RAID6 test Makefile includes `sse2.o` on i386 and x86_64. The test program exercises both `gen_syndrome` and, when available, `xor_syndrome` by simulating parity update runs before recovery checks.

