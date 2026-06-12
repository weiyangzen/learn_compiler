# Research: sources/llvm-project/bolt/include/bolt/Passes/RetpolineInsertion.h

## Purpose
Declares a pass that replaces indirect branches with retpoline sequences/functions to mitigate speculative execution through indirect calls or jumps.

## Important APIs/Data Structures
`IndirectBranchInfo` classifies an indirect branch as memory/register, call/jump, and tail call, storing either a branch register or X86 memory operand. `RetpolineInsertion` caches created retpoline helper functions by string key and defines `AvailabilityOptions` for register `r11` availability.

## Control Flow
`runOnFunctions()` scans for indirect branches, builds `IndirectBranchInfo`, obtains or creates a matching retpoline helper with `getOrCreateRetpoline()`, and rewrites indirect control transfers to call/jump through the helper.

## Dependencies
Depends on `BinaryPasses.h`, X86 memory operand support in `MCPlusBuilder`, target instruction rewriting, and helper function creation in `BinaryContext`.

## Integration Points
Runs as a security hardening transformation before final emission. It creates additional `BinaryFunction` objects and changes indirect branch instruction streams, affecting layout and symbols.

## Risks
Architecture and ABI details matter: scratch-register availability, tail-call semantics, and memory vs register operands require different retpolines. Incorrect classification can break calls or returns.

## Test/Build Signals
Signals include generated retpoline helper functions, rewritten indirect calls/jumps, correct behavior under each `r11` availability option, and absence of remaining unprotected indirect branches when enabled.
