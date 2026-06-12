# Research: sources/llvm-project/bolt/test/X86/bb-with-two-tail-calls.s

## Purpose
This test reproduces a dynostats bug where a basic block contains two tail calls after SCTC, one conditional and one unconditional.

## Important APIs/Data Structures
The fixture uses `_start`, labels `a`, `b`, `c`, `x`, external-looking global targets `e` and `f`, and embedded `FDATA` branch counts. BAT metadata is checked with `llvm-bat-dump`.

## Control Flow
`_start` branches around a block where `ja b` and `jmp c` both become tail calls. The remaining labels create return and jump paths so BOLT can split/delete blocks and still emit address translation.

## Dependencies
It depends on `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, `llvm-bolt`, `llvm-objdump`, `llvm-bat-dump`, SCTC printing, and BAT emission.

## Integration Points
The test exercises BOLT branch statistics, tail-call recognition, SCTC output, and deleted basic block address mapping.

## Risks
Analysis that assumes exactly two successors for branch stats can assert on the tail-call block. Deleted block offsets can also be misreported in BAT.

## Test/Build Signals
The output must not contain the old `BranchInfo.size() == 2` assertion, must print both tail calls, and BAT output must report `_start` with `NumBlocks: 5`.

