# Research: sources/llvm-project/bolt/include/bolt/Passes/LongJmp.h

## Purpose
Declares the long-jump veneer/stub insertion pass, originally for AArch64 short-range branches. It inserts or relaxes stubs so branches can reach targets after BOLT layout changes.

## Important APIs/Data Structures
`LongJmpPass` tracks hot/cold global stub groups, local per-function stubs, shared stubs, tentative function/basic-block addresses, stub bit widths, and insertion counters. Constants describe shortest and longest branch spans.

## Control Flow
The pass repeatedly performs tentative layout, relaxes local branches, checks branch ranges, looks up or creates suitable stubs, replaces branch targets with stubs, relaxes stub sizes, and updates stub addresses until no modification is needed.

## Dependencies
Depends on `BinaryPasses.h`, BOLT function layout data, symbol addresses, branch range and stub-emission support from `MCPlusBuilder`, and final section mapping assumptions.

## Integration Points
Runs late enough to estimate layout but before final emission. It complements function splitting/reordering and AArch64 branch relaxation by producing CFG-level linker-stub equivalents.

## Risks
Tentative layout is an estimate, so worst-case sizing must be conservative. Reusing global or local stubs across hot/cold fragments can misplace code if section distance assumptions are wrong.

## Test/Build Signals
Signals include inserted hot/cold/shared stub counts, no out-of-range branch diagnostics after emission, and correct stub expansion from shorter to larger forms when layout requires it.
