# Research: sources/llvm-project/bolt/lib/Passes/JTFootprintReduction.cpp

## Purpose

`JTFootprintReduction.cpp` implements an x86-only pass that reduces jump-table footprint by converting eligible jump tables to 32-bit entries and rewriting the corresponding indirect jump sequence. It supports normal and PIC jump-table forms and can run in a PIC-only mode that avoids transformations increasing code size.

## Important APIs/Data Structures

The main methods are `checkOpportunities`, `tryOptimizeNonPIC`, `tryOptimizePIC`, `optimizeFunction`, and `runOnFunctions`. The pass tracks `BlacklistedJTs`, `Modified`, dynamic score totals, optimized score, bytes saved, jump-table counts, denied counts, unsupported-pattern counts, and register-unavailability counts.

`checkOpportunities` uses `JumpTable` metadata, `MCPlusBuilder::MCInstMatcher`, block execution counts, and `DataflowInfoManager` liveness. `tryOptimizeNonPIC` scavenges a register after the indirect jump and emits `createIJmp32Frag`. `tryOptimizePIC` recognizes a PIC load/add pattern, emits a 32-bit fragment, sets `OutputEntrySize`, and converts the table type to normal.

## Control Flow

`runOnFunctions` aborts on non-x86 targets and skips basic jump-table mode with relocations. Unless PIC-only mode is enabled, it builds a call graph and register analysis for liveness. It then visits simple, non-ignored, executed functions. For each function it creates `DataflowInfoManager`, clears the jump-table blacklist, checks opportunities, and optimizes eligible jumps.

`checkOpportunities` scans all instructions, finds jump-table users, accumulates dynamic score by jump-table execution, and rejects already blacklisted tables. For non-PIC mode it tries to match a standard indirect jump with scale 8; if matched but no register can be scavenged after the jump, the table is denied. It then tries a PIC pattern requiring scale 4, matching base registers, zero offset, and a base-address matcher. Unsupported patterns are blacklisted. At the end it updates statistics and estimates bytes saved when 8-byte tables can become 4-byte tables.

`optimizeFunction` only examines the last non-pseudo instruction of each nonempty block. If it has a jump table and the table is not blacklisted, it attempts non-PIC then PIC optimization. Successful rewrites mark the function modified. After any modification, instructions annotated `DeleteMe` by matchers are erased.

## Dependencies

This file includes `JTFootprintReduction.h`, `BinaryFunctionCallGraph.h`, `DataflowInfoManager.h`, and command-line support. It depends on `opts::JumpTables`, `opts::JTFootprintOnlyPIC`, x86-specific `MCPlusBuilder` matchers, `RegAnalysis`, `JumpTable` layout fields, and liveness register scavenging.

## Integration Points

The pass changes `JumpTable::OutputEntrySize`, may change `JumpTable::Type` from PIC to normal, rewrites the final indirect jump instruction sequence in a block, deletes matched obsolete instructions via `DeleteMe`, and records modified functions. It integrates with BOLT's output statistics through `BC.outs()`.

## Risks

The pass relies on exact instruction-pattern matching. Unsupported jump-table sequences are conservatively blacklisted, but incorrect matches would affect dispatch correctness. Non-PIC optimization requires a scavenged register; using liveness incorrectly could clobber live state. PIC de-PICification changes table type and addressing, so symbol/reference handling must match target builder expectations. Only the last non-pseudo instruction in a block is rewritten, so unusual layouts may be skipped.

## Test/Build Signals

Expected info output reports whether no changes were made or prints dynamic percentage reduced, affected jump tables, affected indirect jumps, discarded unsupported patterns, register-unavailability discards, and bytes saved. Tests should cover x86-only enforcement, relocation/basic jump-table skip, PIC-only mode, successful non-PIC scale-8 conversion, successful PIC conversion, no-register blacklist, unsupported-pattern blacklist, `DeleteMe` cleanup, and modified-function marking.

