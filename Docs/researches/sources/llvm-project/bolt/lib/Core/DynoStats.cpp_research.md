# Research: sources/llvm-project/bolt/lib/Core/DynoStats.cpp

## Purpose

This file computes and prints dynamic execution statistics for profiled `BinaryFunction` objects. It estimates executed instruction counts, loads, stores, calls, indirect calls, PLT calls, branch categories, jump-table branches, unknown indirect branches, AArch64 veneer calls, and optional per-opcode histograms.

## Important APIs and Data Structures

- `DynoStats::operator<`, `operator==`, `lessThan`, `operator+=`, and `print` provide comparison, accumulation, and reporting.
- `getDynoStats(BinaryFunction &BF)` calculates per-function dynamic stats.
- `DynoStats::Stats` is indexed by `DynoStats::Category` values.
- `OpcodeHistogram` maps opcode to total execution count plus a multimap of top basic-block locations.
- Command-line options `-dyno-stats-scale` and `-print-dyno-opcode-stats` control report scaling and histogram detail.

## Control Flow

`getDynoStats` returns empty stats unless the function is simple, has valid profile data, and has a canonical CFG. It updates layout indices, walks basic blocks in layout order, skips empty or unexecuted blocks, and uses the known block execution count as the multiplier for instruction-level events. It records opcode histogram data before classifying stores, loads, calls, PLT expansions, and branch forms. For branch stats it recognizes jump tables, unknown indirect branches, unconditional branches, conditional tail calls, and forward/backward conditional branches with taken counts.

`DynoStats::print` iterates statistic categories, scales values, optionally compares with another stats object, and emits a sorted opcode histogram if requested. `operator+=` merges category counts and combines top-N opcode source locations.

## Dependencies

The implementation depends on `BinaryFunction`, `BinaryBasicBlock`, `BinaryContext::MIB` instruction queries, `MCInstPrinter`, LLVM command-line support, debug output, and standard sorting/string utilities.

## Integration Points

The stats are consumed by BOLT reporting and optimization comparison flows. It depends on branch-profile metadata stored in `BinaryBasicBlock`, conditional-tail-call annotations maintained by `MCPlusBuilder`, PLT recognition through `BinaryContext::getFunctionForSymbol`, and layout direction queries from `BinaryFunction::isForwardBranch`.

## Risks

The calculation deliberately skips functions that are not fully understood, so aggregate reports can undercount code with invalid profile or noncanonical CFG. PLT call adjustment is noted as architecture-specific and may need updates beyond the modeled x86-style PLT load/jump pattern. Conditional-tail-call annotations can be stripped, so the code has fallback logic based on successor count but still depends on branch metadata. `lessThan` compares keys with a lambda that ignores the right-hand key value, which is unusual and should be validated if used for ordering.

## Test and Build Signals

Tests should build profiled functions with known counts for loads, stores, direct/indirect calls, PLT calls, jump tables, forward/backward conditionals, unconditional branches, and conditional tail calls. Histogram tests should enable `-print-dyno-opcode-stats` and verify top-N merge behavior. AArch64 veneer counting should be covered on AArch64-specific inputs.
