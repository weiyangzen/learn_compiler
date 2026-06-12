# Research: sources/llvm-project/bolt/lib/Passes/PLTCall.cpp

## Purpose

`PLTCall.cpp` implements a pass that optimizes calls to PLT entries by replacing direct calls to PLT functions with indirect calls through the corresponding GOT/PLT symbol sequence. The goal is to avoid PLT call overhead for selected callsites.

## Important APIs/Data Structures

The file defines the `plt` command-line option of type `PLTCall::OptType`, with modes `none`, `hot`, and `all`. The only pass method implemented here is `PLTCall::runOnFunctions`. It uses `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `MCInst`, `MCSymbol`, `BinaryFunction::isPLTFunction`, and `MCPlusBuilder::createIndirectPLTCall`.

## Control Flow

`runOnFunctions` exits immediately when `plt=none`. It iterates over all binary functions and skips functions that `shouldOptimize` rejects. In `hot` mode it also skips functions without execution profile and basic blocks without known execution counts.

Within each selected block, the pass scans instructions for calls. It requires a target symbol, resolves that symbol to a `BinaryFunction`, and checks that the callee is a PLT function. Matching call instructions are replaced with the instruction list returned by `createIndirectPLTCall`, the iterator is advanced across the replacement, the final replacement instruction is annotated with `PLTCall`, and a counter is incremented.

After scanning, if any call was optimized, non-x86 binaries set `BC.RequiresZNow = true`; x86 does not require this because the GOT path is compatible with lazy binding. The pass prints the number of optimized PLT calls.

## Dependencies

The file includes `PLTCall.h` and LLVM command-line support. It depends on target-specific `MCPlusBuilder` support for recognizing calls, extracting target symbols, and producing indirect PLT call sequences.

## Integration Points

The pass mutates `BinaryBasicBlock` instruction lists, annotates replacement instructions with `PLTCall`, and updates `BinaryContext::RequiresZNow` for non-x86 targets. It is controlled by the global BOLT optimization option category and pass-level `shouldOptimize` filtering.

## Risks

Correctness depends on resolving call targets accurately to PLT functions and generating a valid GOT-indirect replacement for the target architecture. In `hot` mode, missing or zero profile data can prevent optimization. On non-x86, failing to link with eager binding would be unsafe, so the pass sets `RequiresZNow` when it makes changes.

## Test/Build Signals

The visible success signal is `BOLT-INFO: <N> PLT calls in the binary were optimized.` Tests should cover all option modes, profile gating in hot mode, non-PLT calls being left unchanged, missing target symbols, replacement annotation, iterator correctness for multi-instruction replacements, and `RequiresZNow` behavior on x86 versus non-x86 contexts.

