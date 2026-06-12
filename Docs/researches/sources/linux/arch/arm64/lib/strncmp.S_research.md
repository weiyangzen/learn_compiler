# Research: sources/linux/arch/arm64/lib/strncmp.S

## Purpose
This file implements optimized ARM64 `strncmp`, combining `strcmp`-style word comparisons with an explicit length limit.

## Important APIs/Data Structures
The exported API is `strncmp`, via `__pi_strncmp`. Important state includes the remaining `limit`, difference/NUL syndrome registers, and distinct paths for aligned, misaligned, and page-end-sensitive comparisons.

## Control Flow
The function handles zero or small limits early, then compares full words while checking both differences and whether the length budget has been exhausted. Misaligned paths reconstruct comparison windows across word boundaries, and the final syndrome check ensures later bytes are masked out when the limit ends inside a word.

## Dependencies
It depends on ARM64 assembler support and is listed in [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This routine extends the same family as `strcmp`, `strlen`, and `strnlen`. Kernel code that needs bounded string comparison gets the architecture-tuned implementation through this file.

## Risks
The main risk is incorrect interaction between NUL detection and limit masking, especially in the misaligned paths. Returning non-zero after the limit should have forced equality is the most likely subtle regression.

## Test/Build Signals
Signals are correct equality at exact limits, proper ordering when mismatch occurs before the limit, and zero when mismatch would have occurred only after the limit.
