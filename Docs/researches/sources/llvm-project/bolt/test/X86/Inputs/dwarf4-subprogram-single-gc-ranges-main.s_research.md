# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-subprogram-single-gc-ranges-main.s

## Purpose
This fixture models DWARF v4 subprogram ranges for a single contiguous `doStuff` function, manually modified so one range starts at zero. The comments identify it as resembling output sometimes produced with basic-block sections and as a test of range handling under garbage-collection-like edge cases.

## Important APIs/Data Structures
The executable symbols are `_Z7doStuffi` and `main`. The debug structures include a CU `DW_AT_ranges`, a `doStuff` subprogram `DW_AT_ranges`, a `main` subprogram using low/high PC, formal parameters, scalar and pointer type DIEs, and two `.debug_ranges` lists. The range-list shape is the key data structure because one entry intentionally uses a zero start.

## Control Flow
Runtime control flow is contiguous: `doStuff` stores `val`, conditionally increments it, and returns it; `main` calls `doStuff(argc)`. Unlike the multiple-range fixture, code is not physically split into unique basic-block sections, but the debug info still uses range lists to describe function coverage.

## Dependencies
The fixture depends on DWARF v4 range-list interpretation where base addresses and zero values have special meaning. It also depends on `.text._Z7doStuffi` and `.text.main` function sections, standard `.debug_abbrev`, `.debug_info`, `.debug_ranges`, `.debug_str`, and `.debug_line` sections, and stable local labels around function boundaries.

## Integration Points
BOLT range rewriting must distinguish a real zero-valued range boundary from an end-of-list marker and from a discarded-code signal. This file integrates with tests for handling empty, relocated, or garbage-collected ranges while still preserving the callable `doStuff` and `main` debug records.

## Risks
The main risk is treating the zero start as a terminator or invalid address and dropping the subprogram range. Another risk is normalizing the range into a low/high PC pair and losing the exact edge case the fixture exists to protect. Any linker garbage collection in a surrounding test can make the distinction between absent code and zero-based ranges sharper.

## Test/Build Signals
Signals include successful assembly and a range dump where `.Ldebug_ranges1` remains present for `_Z7doStuffi`. A BOLT regression should verify that no diagnostic reports a malformed range list and that rewritten debug info still resolves source lines for both `doStuff` and `main`.
