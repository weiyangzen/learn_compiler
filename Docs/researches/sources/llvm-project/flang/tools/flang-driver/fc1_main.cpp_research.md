# Research: sources/llvm-project/flang/tools/flang-driver/fc1_main.cpp

## Purpose
Implements the frontend compiler entry point used for `flang -fc1` jobs.

## Important APIs/Data Structures
Key functions are `printSupportedCPUs` and `fc1_main`. Important objects are `CompilerInstance`, `CompilerInvocation`, frontend diagnostics, parsed args, and target registry data.

## Control Flow
`fc1_main` sets up native targets, parses frontend arguments into a compiler invocation, handles special CPU listing requests, creates diagnostics, executes the requested frontend action, and returns an exit status.

## Dependencies
Depends on Flang frontend compiler instance/invocation/tool utilities, diagnostic buffering, Clang driver diagnostics/options, LLVM target registry, and target initialization.

## Integration Points
Integrated with `driver.cpp` via in-process `executeFC1Tool`; lit tests also call `%flang_fc1` directly for semantic/parser/lowering checks.

## Risks
Risks include diagnostic buffering order, target initialization gaps, unsupported CPU queries, and argument parsing differences between top-level driver and `-fc1` mode.

## Test/Build Signals
Build signal is the `flang` executable compiling. Test signals are `%flang_fc1` semantic/lowering/parser tests and driver tests that expect exact frontend diagnostics.
