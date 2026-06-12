# Research: sources/llvm-project/lld/test/COFF/Inputs/msvclto-order-a.ll

## Purpose
First module in an MSVC LTO order test. It defines `foo` with no dependencies to contrast with a second module that has an unresolved call.

## Important APIs/Data Structures
Uses x86_64 Windows MSVC target and `define void @foo()`.

## Control Flow
LTO compiles this module into a definition of `foo`. In combination tests, lld's diagnostic or symbol processing order can be compared against the second module.

## Dependencies
Depends on LLVM LTO and COFF symbol resolution.

## Integration Points
Paired with `msvclto-order-b.ll` to test deterministic handling of duplicate or ordered LTO inputs.

## Risks
Because both modules define `foo`, changing this one can alter duplicate symbol or diagnostic ordering coverage.

## Test/Build Signals
Expected signals are deterministic link output or diagnostics when paired with the dependent module.

