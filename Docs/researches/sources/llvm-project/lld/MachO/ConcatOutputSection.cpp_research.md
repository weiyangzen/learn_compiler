# Research: sources/llvm-project/lld/MachO/ConcatOutputSection.cpp

## Purpose
Implements concatenated Mach-O output sections and ARM-style branch-range thunk insertion for text sections. It assigns output offsets, merges flags, creates synthetic thunk input sections, and writes inputs and thunks in final address order.

## Important APIs and Data Structures
Defines global `concatOutputSections` and `thunkMap`. Core methods are `ConcatOutputSection::addInput()`, `finalizeOne()`, `finalizeContents()`, `writeTo()`, `finalizeFlags()`, `getOrCreateForInput()`, `maybeRenameSection()`, plus `TextOutputSection::needsThunks()`, `estimateBranchTargetThresholdVA()`, `finalize()`, and `writeTo()`.

## Control Flow
Ordinary concat sections align `size` and `fileSize`, set each input's `outSecOff`, mark it final, and write data at that offset. Text finalization first decides whether branch ranges can overflow. If thunks are needed, it pre-counts branch call sites, finalizes input sections within forward range, scans sorted branch relocations by address, and either leaves direct calls, retargets to a reachable existing thunk, or creates a new thunk. New thunk sections are finalized immediately and appended to `thunks`. Writing then merges ordinary inputs and thunks by output offset.

## Dependencies
Uses `Config.h`, output segments, symbol table, symbols, synthetic sections, target hooks, Mach-O section constants, and common linker allocation/logging helpers.

## Integration Points
`Driver.cpp` gathers input sections into concat sections. Target files provide `usesThunks()`, branch ranges, `populateThunk()`, and thunk size. Writer code calls section finalization and `writeTo()`. ICF affects thunk key canonicalization and folded branch targets.

## Risks
Relocations are asserted to be sorted in descending offset before reverse iteration; malformed or ld64 `-r` outputs may violate this. Slop underestimation can fatal with thunk range overrun. The branch-target threshold optimization applies only to zero-addend calls into stubs. Global `thunkMap` state must be reset per link. Incorrect section renaming can merge incompatible flags.

## Test and Build Signals
Important tests cover large ARM64 outputs needing thunks, branch addends, calls to stubs and Objective-C stubs near the end of text, `--slop-scale`, ICF folded symbols, section renaming, and output bytes for interleaved thunks.
