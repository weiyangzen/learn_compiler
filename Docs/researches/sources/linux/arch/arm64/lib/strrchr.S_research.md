# Research: sources/linux/arch/arm64/lib/strrchr.S

## Purpose
This file implements the ARM64 `strrchr` routine that finds the last occurrence of a byte in a NUL-terminated string.

## Important APIs/Data Structures
The exported API is `strrchr`, via `__pi_strrchr`. The only persistent state is `x3`, which caches the most recent matching address.

## Control Flow
The function scans the string byte-by-byte, updating the saved match pointer each time the target byte appears. When the terminating NUL is found, it returns the last saved match or zero if none was seen.

## Dependencies
It depends only on assembler support and is included by [`sources/linux/arch/arm64/lib/Makefile`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/Makefile).

## Integration Points
This is a basic exported string primitive in the ARM64 lib set. Unlike the more optimized search functions, it favors straightforward control flow over word-at-a-time complexity.

## Risks
The main risk is mishandling the search for `'\0'`, but the code's explicit termination behavior keeps the implementation easy to audit. Performance is linear and simple, so correctness dominates.

## Test/Build Signals
Signals are correct return of the last matching byte, zero for absent bytes, and correct behavior when the search byte is the terminator.
