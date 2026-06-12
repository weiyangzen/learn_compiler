# Research: sources/llvm-project/bolt/lib/Passes/StokeInfo.cpp

## Purpose
This file implements the `StokeInfo` pass, which extracts per-function metadata for STOKE and writes it to a CSV file selected by `-stoke-out`. It filters unsupported functions, records structural and profile-derived properties, and summarizes live-in/live-out register sets.

## Important APIs and Data Structures
Important methods are `StokeInfo::runOnFunctions`, `checkFunction`, `checkInstr`, and helper `getRegNameFromBitVec`. `StokeFuncInfo` is the main output record; this file fills fields such as function name, file offset, size, instruction and block counts, loop information, hot and total estimated size, score, call/memory flags, RIP-relative-use flag, `DefIn`, and `LiveOut`.

The pass uses `BinaryFunctionCallGraph`, `RegAnalysis`, `DataflowInfoManager`, liveness analysis, default def-in/live-out masks, and register-name strings from `MCRegisterInfo`.

## Control Flow
`runOnFunctions` requires X86, opens the output CSV, builds a call graph and register analysis, initializes default register masks from `MCPlusBuilder`, writes the CSV header, then iterates all binary functions. For each function it constructs a `DataflowInfoManager`, resets a `StokeFuncInfo`, and writes the row only if `checkFunction` succeeds.

`checkFunction` rejects non-simple, multi-entry, empty, or very large functions. It records metrics, loop metadata, estimated sizes, and score, then calls `checkInstr`. It uses liveness at the first non-pseudo entry instruction to compute masked default live-ins and `RegAnalysis::getFunctionClobberList` to compute masked live-outs. `checkInstr` marks functions omitted for exception handling or indirect calls and records direct calls, pushes, non-stack/non-PC-relative stores, and PC-relative addressing.

## Dependencies
The file depends on `StokeInfo.h`, BOLT call graph construction, `DataflowInfoManager`, `RegAnalysis`, `BinaryFunction`, `BinaryBasicBlock`, target instruction helpers, and LLVM command-line support.

## Integration Points
The pass is a reporting/export pass rather than an optimizer. Its integration point is the CSV written by `StokeFuncInfo::printCsvHeader` and `printData`, plus BOLT analyses that provide liveness, clobber, loop, and function-score data.

## Risks
The output is X86-specific and exits on other targets. Unsupported cases are often represented by the `Omitted` field rather than by dropping the row, but `checkFunction` also silently skips some functions. The heap/stack output classification is explicitly approximate. Indirect calls, exception handling, and large functions are excluded, so downstream STOKE consumers must treat the CSV as a filtered dataset.

## Test and Build Signals
Build signals include successful linkage with STOKE info headers and `StokeFuncInfo` CSV methods. Runtime signals include `STOKE-INFO` begin/end logging and a required-output-file warning when `-stoke-out` is missing. Tests should validate CSV headers and rows, X86-only rejection, filtering for non-simple or large functions, indirect-call omission, EH omission, register-set names, and direct-call/stack/heap/RIP flags.
