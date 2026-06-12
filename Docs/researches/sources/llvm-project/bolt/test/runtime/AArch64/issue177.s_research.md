# Research: sources/llvm-project/bolt/test/runtime/AArch64/issue177.s

## Purpose
This regression test covers BOLT handling of AArch64 `MOVW_UABS_G*` relocation sequences that materialize an absolute function address.

## Important APIs and Data Structures
The relevant symbols are `test` and `main`. `main` builds `test`'s address with `movz` and several `movk` instructions using `#:abs_g*_nc:` relocations, then branches through `x0`.

## Control Flow
The test builds a non-PIE executable, rewrites it with BOLT using trapped old code, and executes the rewritten binary. Correct relocation updates make the branch reach `test`.

## Dependencies
It depends on AArch64 relocation encoding, clang/linker support for absolute MOVW relocations, and BOLT relocation rewriting.

## Integration Points
It integrates BOLT's AArch64 relocation backend with issue-regression coverage from the upstream tracker.

## Risks
If any relocation fragment is not rewritten consistently, the materialized address is corrupt and execution branches to the wrong place.

## Test/Build Signals
Signals are successful BOLT rewrite and successful execution of `%t.bolt` with `--trap-old-code`.
