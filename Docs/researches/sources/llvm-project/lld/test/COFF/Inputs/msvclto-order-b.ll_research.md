# Research: sources/llvm-project/lld/test/COFF/Inputs/msvclto-order-b.ll

## Purpose
Second module in an MSVC LTO order test. It defines `foo` but calls undefined `doesntexist`, creating a controlled diagnostic path.

## Important APIs/Data Structures
Declares `void @doesntexist()` and defines `void @foo()` that calls it.

## Control Flow
During LTO/link, the module contributes `foo` and an unresolved external call. The parent test can check whether diagnostics and object ordering are stable.

## Dependencies
Depends on LLVM LTO, undefined symbol diagnostics, and duplicate/ordered symbol handling in lld COFF.

## Integration Points
Used with `msvclto-order-a.ll` and often `msvclto.s` to validate MSVC LTO ordering behavior.

## Risks
Resolving or removing `doesntexist` eliminates the intended error case. Renaming `foo` removes duplicate-name pressure.

## Test/Build Signals
Expected signal is a stable undefined-symbol diagnostic for `doesntexist` and deterministic behavior regardless of LTO input order.

