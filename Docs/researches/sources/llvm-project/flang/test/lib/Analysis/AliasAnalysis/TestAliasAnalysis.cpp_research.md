# Research: sources/llvm-project/flang/test/lib/Analysis/AliasAnalysis/TestAliasAnalysis.cpp

## Purpose
Registers FIR alias-analysis test passes used by `fir-opt` to expose alias and mod/ref behavior in textual regression tests.

## Important APIs/Data Structures
Defines pass structs `TestFIRAliasAnalysisPass`, `TestFIRAliasAnalysisModRefPass`, `TestCallMemoryEffectsModel`, and `TestFIRAliasAnalysisModRefCallEffectsPass`, then exports `fir::test::registerTestFIRAliasAnalysisPass()`.

## Control Flow
Each pass runs over MLIR operations, queries MLIR/FIR alias-analysis interfaces or memory-effect models, and prints deterministic results for FileCheck. Registration makes the passes available only when test libraries are linked into `fir-opt`.

## Dependencies
Depends on MLIR alias analysis, side-effect interfaces, pass infrastructure, Flang FIR alias analysis, and FIR ops.

## Integration Points
Integrated through `test/lib/Analysis/AliasAnalysis/CMakeLists.txt` and `tools/fir-opt/CMakeLists.txt` when `FLANG_INCLUDE_TESTS` is enabled. Lit alias-analysis tests call the registered pass names.

## Risks
Risks include changing printed output formats, not preserving operations while querying effects, and divergence between test-only models and production alias-analysis behavior.

## Test/Build Signals
Build signal is `FIRTestAnalysis` compiling and linking into `fir-opt`. Test signal is alias-analysis lit tests passing FileCheck expectations.
