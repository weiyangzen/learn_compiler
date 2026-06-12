# Research: sources/llvm-project/libc/config/linux/i386/headers.txt

## Purpose
Declares the minimal public headers for i386 Linux LLVM libc.

## Important APIs/data structures
`TARGET_PUBLIC_HEADERS` contains `libc.include.assert` and `libc.include.cpio`.

## Control flow
The file is a single unconditional CMake list assignment.

## Dependencies
Depends on assert and cpio header targets.

## Integration points
Pairs with the minimal i386 entrypoint inventory and controls the visible include set for that target.

## Risks
The header set does not include `errno` even though errno is the only selected entrypoint, which may be intentional but is a notable mismatch.

## Test/build signals
Generated header target resolution and simple i386 header compile checks are the main signals.
