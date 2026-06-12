# Research: sources/llvm-project/bolt/test/X86/cmov-conversion.s

## Purpose
This broad regression test verifies BOLT's branch-to-CMOV conversion decisions across hot diamonds, non-hot paths, max-selection loops, memory operands, loops, and back-to-back candidates.

## Important APIs/Data Structures
The file defines `_start` plus many functions: `CmovInHotPath`, `CmovNotInHotPath`, `MaxIndex`, `MaxIndex_unpredictable`, `MaxValue`, `BinarySearch`, `Transform`, several `test_cmov_memoperand*` cases, `test_memoperand_loop`, and `CmovBackToBack`. `FDATA` supplies branch profiles.

## Control Flow
Most functions implement small branch diamonds where one side assigns a value before converging. Negative cases include memory operands, conflicting directions, address reuse, and transformations that should not be converted.

## Dependencies
The test requires system Linux, `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, `llvm-bolt`, and `FileCheck`.

## Integration Points
It exercises `--cmov-conversion` with thresholds forced permissive and checks BOLT's per-function conversion statistics and printed transformed instructions.

## Risks
Over-conversion can introduce unsafe memory loads, clobber address dependencies, or change branch semantics. Under-conversion can miss profitable static candidates.

## Test/Build Signals
BOLT must report the expected per-function conversion counts and total `converted static 8/8`, with checked `cmovle`/`cmovbe` instructions in selected functions.

