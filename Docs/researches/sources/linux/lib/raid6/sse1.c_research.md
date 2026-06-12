# Research: sources/linux/lib/raid6/sse1.c

## Purpose
This file provides 32-bit x86 RAID6 syndrome generation backends using MMX/SSE1-era instructions. It exists only under `CONFIG_X86_32` and offers two unroll variants, `sse1x1` and `sse1x2`, optimized with prefetch and non-temporal stores.

## Important APIs/Data Structures
The registered algorithm descriptors are `raid6_sse1x1` and `raid6_sse1x2`. Both provide `gen_syndrome`, no `xor_syndrome`, `raid6_have_sse1_or_mmxext()` as their validity test, a name string, and cache-hint flag `1`. The code reuses `raid6_mmx_constants.x1d` from `raid6/mmx.c` for GF reduction by polynomial `0x1d`.

## Control Flow
`raid6_have_sse1_or_mmxext()` requires MMX and either XMM or AMD MMXEXT. `raid6_sse11_gen_syndrome()` processes 8 bytes at a time, initializes P and Q from the highest data disk, then walks lower disks while doubling Q in GF(2^8), applying the reduction mask, and XORing each data word into P and Q. `raid6_sse12_gen_syndrome()` performs the same algorithm over two 8-byte lanes per iteration. Both finish with `sfence` and `kernel_fpu_end()`.

## Dependencies
The file depends on `<linux/raid/pq.h>`, `x86.h`, MMX registers, `prefetchnta`, `movntq`, and kernel FPU context management. It assumes the RAID6 framework supplies aligned page buffers and byte sizes that match the unroll width.

## Integration Points
These descriptors are included in x86 RAID6 algorithm selection for 32-bit builds. They are generation-only providers, so read-modify-write parity updates must use another backend when `xor_syndrome` is required.

## Risks
MMX state must be protected by `kernel_fpu_begin/end`; any early exit inside those regions would be unsafe. The file is compiled only on x86_32, so it can bit-rot relative to 64-bit-only build coverage. The assembly is sensitive to register allocation and assumes non-temporal writes are appropriate for full stripe/page writes.

## Test/Build Signals
The userspace RAID6 test Makefile includes `sse1.o` for i386 builds. Functional validation comes from `raid6test` generating syndromes with this backend and testing recovery through available recovery backends.

