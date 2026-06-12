# Research: sources/llvm-project/bolt/test/X86/bug-reorder-bb-jrcxz.s

## Purpose
This regression test ensures BOLT does not place a `jrcxz` instruction too far from its target when block reordering and function splitting are enabled.

## Important APIs/Data Structures
The central function is `main`, with a hot block `.hot` and a cold label `.Lcold`. Embedded `FDATA` marks execution count and an edge from entry to `.hot`.

## Control Flow
`main` starts with `jrcxz .Lcold`; the hot fallthrough path returns, while `.Lcold` zeroes `%eax` and returns.

## Dependencies
The test requires system Linux, `llvm-mc`, `link_fdata`, `llvm-strip`, `%clang`, and `llvm-bolt`.

## Integration Points
It integrates with BOLT's `--reorder-blocks=ext-tsp`, `--split-functions`, and no-relocation mode (`--relocs=0`) where code fragments can be separated.

## Risks
`jrcxz` has a one-byte signed offset restriction. If BOLT splits the instruction and destination into distant fragments, the final link/emission step can fail or encode an invalid branch.

## Test/Build Signals
The lit command succeeds when BOLT can process the binary under the requested block reordering and splitting options without link-time branch range failure.

