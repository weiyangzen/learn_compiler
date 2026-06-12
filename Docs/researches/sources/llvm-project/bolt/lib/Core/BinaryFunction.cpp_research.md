# Research: sources/llvm-project/bolt/lib/Core/BinaryFunction.cpp

## Purpose
`BinaryFunction.cpp` implements most of BOLT's low-level function model behavior. It owns the lifecycle from raw input bytes to symbolic instructions, basic blocks, CFG, branch/jump-table/exception/CFI/profile cleanup, graph dumps, block insertion, output-address translation, and relocation bookkeeping. The file is the main operational core behind `BinaryFunction`, while profile-specific routines are split into `BinaryFunctionProfile.cpp`.

## Important APIs/Data Structures
- `BinaryFunction`: represents one input or injected function, including names, symbols, original section/address/size, instructions before CFG, `BinaryBasicBlock` lists after CFG, `FunctionLayout`, jump tables, relocations, CFI state, EH call sites, profile counters, output ranges, and state transitions.
- State model: `Empty`, `Disassembled`, `CFG`, `CFG_Finalized`, `EmittedCFG`, and `Emitted`, printed by a local `operator<<`.
- Disassembly/CFG APIs: `disassemble`, `buildCFG`, `postProcessCFG`, `validateCFG`, `fixBranches`, `postProcessBranches`, `postProcessIndirectBranches`, and `validateInternalBranches`.
- Reference and relocation APIs: `handlePCRelOperand`, `handleExternalReference`, `scanExternalRefs`, `addRelocation`, `getData`, `getInstructionAtOffset`, `getInstructionContainingOffset`, and pending origin-section relocation updates.
- Control-flow metadata: `Labels`, `TakenBranches`, `IgnoredBranches`, `SecondaryEntryPoints`, `ExternallyReferencedOffsets`, `UnknownIndirectBranchOffsets`, `JumpTables`, `JTSites`, and `BasicBlockOffsets`.
- CFI machinery: `annotateCFIState`, `normalizeCFIState`, `finalizeCFIState`, `replayCFIInstrs`, `unwindCFIState`, local `CFISnapshot` and `CFISnapshotDiff`, plus CIE/FDE CFI maps and restore-equivalent tracking.
- Layout/mutation helpers: `insertBasicBlocks`, `splitEdge`, `replaceJumpTableEntryIn`, `disambiguateJumpTables`, `deleteConservativeEdges`, `markUnreachableBlocks`, and `eraseInvalidBBs`.
- Output/debug helpers: `updateOutputValues`, `getOutputAddressRanges`, `translateInputToOutputAddress`, `translateInputToOutputRange`, graph/loop printers, and hash/DFS helpers.

## Control Flow
The normal lifecycle starts with `disassemble`. It obtains bytes from the origin section, installs a target symbolizer, creates an initial label, walks instructions by offset, skips data-in-code/constant-island regions, decodes instructions, validates optional re-encoding, rewrites direct branch/call targets to symbols, identifies external references and tail calls, handles indirect branches and jump tables, records debug-line row clusters, preserves offsets for profiling/BAT, and stores symbolic instructions in offset order. Non-simple or ignored functions clear instruction state and return a non-fatal error where appropriate.

`buildCFG` consumes the disassembled instruction map. Labels and terminators define block boundaries; CFI placeholders are inserted at offsets; nops receive offset annotations for profile tracking; taken branches are registered as CFG successors; fall-through successors are inferred; landing pads/throwers, CFI entry states, and GNU args size invoke annotations are computed; layout is initialized to original order; intermediate instruction maps are cleared; and indirect branches/internal relocation claims are validated. If validation fails in relocation mode, the function remains present but is marked non-simple to avoid unsafe optimization.

`postProcessCFG` handles conditional tail-call splitting, profile post-processing, branch/CFG consistency cleanup, ignored-branch cleanup, and removal of offset annotations unless address translation or instrumentation still needs them.

`fixBranches` is run after layout changes. It removes or rewrites unconditional branches, reverses conditional branches when beneficial, maintains fall-through correctness, handles duplicate conditional successors, and adds explicit branches when final layout no longer matches CFG fall-through.

CFI processing is multi-stage. `annotateCFIState` assigns each block an effective CFI state in original order. `normalizeCFIState` expands remember/restore pairs into concrete equivalent unwind sequences. `finalizeCFIState` repairs CFI state at block boundaries after reordering/splitting, then removes remember/restore pseudo instructions.

After emission/linking, `updateOutputValues` resolves the primary symbol, cold fragment symbols, constant-island symbols, output sizes, and per-basic-block output ranges. Debug consumers then use `translateInputToOutputAddress` and `translateInputToOutputRange` to map original instruction/range addresses to output locations.

## Dependencies
- Heavy dependency on `BinaryContext` for target information, disassemblers, symbolizers, MC builders, sections, binary data, jump tables, relocations, address maps, and diagnostics.
- Depends on `BinaryBasicBlock`, `FunctionLayout`, `JumpTable`, `Relocation`, `DynoStats`, hash utilities, `NameResolver`, and target-specific `MCPlusBuilder`.
- Uses LLVM MC/disassembler/object APIs, DWARF line/CFA structures, dominator tree and loop info implementations, regex/demangling/hash utilities, and graph writer support.
- Interacts with `BinaryFunctionProfile.cpp` through `postProcessProfile`, execution counts, branch info, and profile validity flags.
- Feeds `BinaryEmitter.cpp` with finalized layout, labels, CFI, LSDA, constant islands, jump tables, and address-translation labels.

## Integration Points
- Receives symbols, sections, relocations, and binary data from object parsing through `BinaryContext`.
- Produces CFGs used by BOLT optimization passes, function layout/reordering, splitting, instrumentation, and call graph construction.
- Exposes hashes, DFS order, loop info, graph dumps, and function score for analysis and optimization decisions.
- Coordinates with relocation mode by scanning references for ignored/non-simple functions and emitting pending relocations or instruction patches back into origin sections.
- Coordinates with debug info through row clustering during disassembly, CFI normalization, output range tracking, and input-to-output translation.
- Coordinates with jump-table ownership and relocation handling by creating labels/secondary entry points, adding table-derived branches, duplicating ambiguous tables, and updating table entries when CFG edges are split.

## Risks
- The file combines many target-specific heuristics. x86 NOP preservation, AArch64 veneers/relaxation/constant islands, RISC-V relocations, and PIC jump-table patterns are all sensitive to instruction encoding assumptions.
- Non-simple vs ignored behavior differs between relocation and non-relocation modes; incorrectly marking a function simple can cause unsafe rewriting, while incorrectly ignoring one loses optimization opportunities or requires reference patching.
- Indirect branch classification is conservative and profile/layout-sensitive. Misclassifying a tail call as a jump table, or vice versa, can produce invalid CFG or wrong interprocedural references.
- CFI normalization removes remember/restore state and emits synthesized unwind changes; unsupported or mishandled CFI operations can break unwinding after block reordering.
- Address translation assumes relative offsets inside basic blocks mostly remain intact; the file explicitly notes this as a limitation.
- `BinarySection::hash` and other relocation consumers depend on consistent relocation state after `scanExternalRefs`, `addRelocation`, and section pending relocation flushing.

## Test/Build Signals
- Built as part of `LLVMBOLTCore` and depends on successful compilation with many LLVM MC/DWARF/Object headers.
- Strong runtime signals include successful BOLT optimization of binaries with direct/indirect branches, jump tables, exceptions, split hot/cold code, debug info, AArch64 veneers/constant islands, RISC-V relocations, and relocation/non-relocation modes.
- Internal assertions validate CFG invariants, CFI state assumptions, jump-table ownership, symbol lookups, and output address ordering in debug builds.
- Targeted tests should cover disassembly failures, AVX-512 trap/ignore paths, multi-entry functions, conditional tail calls, EH landing pads, branch fixing after layout reorder, ambiguous jump-table duplication, and BAT/debug address translation.
