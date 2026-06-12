# Research: sources/llvm-project/flang/test/Analysis/AliasAnalysis/gen_mod_ref_test.py

## Purpose
Generates or transforms alias-analysis mod/ref test expectations from FIR/MLIR test text, reducing manual FileCheck boilerplate for call memory-effect cases.

## Important APIs/Data Structures
Uses Python `sys` and `re`; the important data is line-oriented input with call-like operations and generated check strings that describe expected mod/ref behavior.

## Control Flow
The script reads test input, matches relevant operations with regular expressions, and prints derived check lines. It is designed as a helper for maintaining lit tests rather than as part of normal test execution.

## Dependencies
Depends only on Python standard library. It assumes the syntax of FIR alias-analysis test files and the expected textual output of the test pass remain stable.

## Integration Points
Integrated with `test/lib/Analysis/AliasAnalysis/TestAliasAnalysis.cpp` and lit tests that exercise FIR alias-analysis mod/ref results through `fir-opt` test passes.

## Risks
Risks are regex drift when MLIR syntax changes and over-generation of checks that obscure intended semantic differences.

## Test/Build Signals
Test/build signal is indirect: generated checks should pass under lit when run through alias-analysis test passes. The script itself can be smoke-tested by running it on representative MLIR input.
