# Research: sources/linux/arch/arm64/lib/memchr.S

## Purpose
This file implements the optimized ARM64 `memchr` routine that searches a bounded memory region for the first byte match.

## Important APIs/Data Structures
The exported API is `memchr`, via `__pi_memchr`. It uses replicated-byte constants `REP8_01` and `REP8_7f` plus word-at-a-time match detection in 64-bit registers.

## Control Flow
The function normalizes the target byte, processes full 8-byte words first, XORs each word against a repeated target-byte pattern, and uses the classic zero-byte detection trick to identify any matching lane. If a match is found, it uses `clz` after endian normalization to compute the matching byte address; otherwise it falls back to a byte loop for the tail.

## Dependencies
It depends only on ARM64 assembler support and is built unconditionally through [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This is one of the architecture-provided string/memory primitives exported to the kernel. Its algorithm is similar in style to the local `strlen`, `strcmp`, and `memcmp` implementations.

## Risks
Risks center on endian handling in the `clz` path and correct treatment of short buffers where the word loop is skipped. Any off-by-one error returns the wrong pointer or misses a match.

## Test/Build Signals
Signals include correct results for empty inputs, tail-only matches, word-loop matches, and not-found cases on both little- and big-endian builds.
