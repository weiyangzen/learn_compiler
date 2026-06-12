# Research: sources/llvm-project/bolt/lib/Rewrite/BoltDiff.cpp

## Purpose
`BoltDiff.cpp` implements `RewriteInstance::compare` for the `boltdiff` tool. It compares two profiled binaries, maps functions and basic blocks between them, normalizes hotness scores, and prints reports for function, basic-block, edge, hottest-function, and unmapped-function differences.

## Important APIs/Data Structures
The core implementation is the private `RewriteInstanceDiff` class. It stores two `RewriteInstance` references, function maps from binary 2 to binary 1, basic-block maps, edge-difference maps, reverse block-to-function maps, mapped-function sets, lookup maps by name/hash/LTO common name, hotness multimaps, LTO aggregation maps, and a final score map. `EdgeTy` is a tuple of source block, destination block, and normalized score. Helper functions manage colored percentage output and optional color modes.

## Control Flow
`RewriteInstance::compare` prints total execution scores, optionally prints binary-2 score change normalized by binary 1, rejects empty-score inputs, optionally runs ICF on both binaries, then constructs `RewriteInstanceDiff`. The diff constructor calls `compareAndReport`, which builds lookup maps, matches functions by exact name, optional hash, and optional LTO common name, runs program stats passes, optionally aggregates LTO variant scores, matches basic blocks only for functions with identical opcode sequences and successor structure, then prints function, basic-block, edge, and hottest-function reports. Optional flags print unmapped functions, profiled-unmapped functions, changed CFGs, and selected basic blocks.

## Dependencies
The file depends on `RewriteInstance`, `BinaryContext`, `BinaryFunction`, `BinaryBasicBlock`, `IdenticalCodeFolding`, profile score APIs, BOLT LTO-name utilities, LLVM command-line options, STL helpers, and raw stream formatting/color support.

## Integration Points
`boltdiff` uses this method after both binaries have been loaded, disassembled, and profiled enough to compute total scores and function/block hotness. Pre-pass ICF can normalize identical function bodies before comparison. The output is a user-facing diagnostic report rather than an optimization input, but it reuses BOLT profile scores, CFG layouts, branch info, and program stats passes.

## Risks
Function matching prefers the first successful strategy and may conflate overloaded aliases, hash collisions, or LTO variants. Basic-block and edge matching only occurs when opcode sequences and successor order match exactly, so changed functions are excluded from BB/edge reports. Score normalization depends on total score selection and can be misleading if profiles differ in collection duration or sampling rate. Some reporting loops use `Printed++ == DisplayCount`, which prints one more item than a strict less-than guard would. LTO aggregation reduces noise but can also hide per-variant shifts.

## Test/Build Signals
Tests should cover exact-name, hash, and LTO matching; unmapped and profiled-unmapped reports; normalized-by-binary-1 output; zero-score rejection; ICF pre-pass invocation; identical and changed function CFGs; basic-block and edge difference ordering; color-independent formatting; and display-count behavior. Build signal is successful linkage with rewrite, profile, utility, and ICF pass components.
