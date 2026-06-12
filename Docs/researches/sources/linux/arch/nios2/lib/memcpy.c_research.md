# Research: sources/linux/arch/nios2/lib/memcpy.c

## Purpose
This translation unit implements architecture memcpy implementation for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `_wordcopy_fwd_aligned`, `_wordcopy_fwd_dest_aligned`.
- Important macros and constants include `op_t`, `OPSIZ`, `reg_char`, `MERGE`, `BYTE_COPY_FWD`, `WORD_COPY_FWD`.
- The file is built around dependencies from `<linux/types.h>`.

## Control Flow
- The source is organized around `_wordcopy_fwd_aligned`, `_wordcopy_fwd_dest_aligned`, which appear in the order callers or boot paths consume them.

## Dependencies
- Direct include dependencies are `<linux/types.h>`.

## Integration Points
- This file backs architecture-specific helper declarations from `sources/linux/arch/nios2/include/asm/string.h` or related generic kernel interfaces.
- The build is controlled by `sources/linux/arch/nios2/lib/Makefile` and linked into the wider Nios II port.

## Risks
- These low-level primitives are widely reused, so off-by-one logic, overlap mistakes, or missing barriers can propagate corruption far from the original call site.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `_wordcopy_fwd_aligned`, `_wordcopy_fwd_dest_aligned` is a direct build signal for this file.
- Architecture selftests or generic kernel paths that stress copies, atomic updates, or delay loops are the most relevant functional checks.
