# Research: sources/llvm-project/bolt/test/runtime/X86/fdata-escape-chars.ll

## Purpose
This LLVM IR test verifies that BOLT instrumentation, fdata parsing, `link_fdata`, and `perf2bolt` correctly escape symbol names containing spaces and backslashes.

## Important APIs and Data Structures
Important functions are `symb_w_whitespace`, `symb_backslash_b`, internal `static_symb_backslash_b`, and `main`; the companion inputs rename these symbols and provide preaggregated profile records.

## Control Flow
The test lowers IR to assembly, builds an executable, renames symbols with `llvm-objcopy`, instruments and runs it, checks generated fdata escaping, consumes that fdata with BOLT, then repeats through a preaggregated profile path using `perf2bolt -pa`.

## Dependencies
It depends on llc, clang, llvm-objcopy, BOLT instrumentation, `link_fdata`, perf2bolt, and FileCheck.

## Integration Points
It integrates escaping rules across all BOLT profile producers and consumers.

## Risks
Whitespace and trailing backslashes can corrupt tokenization if not escaped exactly. The test also covers static symbol suffixing such as `/1(*2)`.

## Test/Build Signals
Signals are FileCheck matches for escaped fdata lines and finalized BOLT output showing expected execution counts for all renamed functions.
