# Research: sources/llvm-project/bolt/lib/Rewrite/BinaryPassManager.cpp

## Purpose
`BinaryPassManager.cpp` defines BOLT's binary-function pass manager and the standard rewrite optimization pipeline. It registers command-line controls for many passes, runs enabled passes with timing and dyno-stat accounting, verifies CFGs when requested, and handles pass-specific printing and graph dumping.

## Important APIs/Data Structures
The main type is `BinaryFunctionPassManager`, with `runPasses` and static `runAllPasses`. It stores ordered pairs of enable flags and `std::unique_ptr<BinaryFunctionPass>`. It defines timer group names and many `cl::opt` flags controlling pass enablement and diagnostic printing. Registered pass classes include profile/stat passes, normalization, architecture fixups, ICF, memcpy specialization, indirect call promotion, layout and splitting passes, branch fixups, function reordering, finalization, frame optimization, section assignment, lowering, annotation lowering, and MC-state cleanup.

## Control Flow
`runPasses` iterates the registered pass list in order, skips disabled passes, announces start/finish at verbose levels, times each pass, executes `runOnFunctions` under `callWithDynoStats`, returns errors immediately, optionally validates every function CFG, and prints/dumps selected functions when global or pass print options are set. `runAllPasses` constructs a manager, conditionally registers architecture-specific and option-specific passes, and encodes the pipeline order manually. Early passes establish stats, validation, instrumentation/hugify, shortening, nop removal, and normalized CFGs; middle passes optimize calls, layout, splitting, branches, and ordering; late passes finalize functions, optimize frames, assign sections, lower instructions and annotations, and clean MC state.

## Dependencies
The file depends on the broad BOLT pass library, `BinaryPassManager.h`, command-line options, timers, raw streams, formatting, `std::accumulate`, and the target-specific feature checks on `BinaryContext` such as x86, AArch64, RISC-V, and relocation mode.

## Integration Points
This is the central coordinator for BOLT rewrite-time transformations. It consumes profile data already attached to functions, invokes passes that mutate CFGs and instructions, emits diagnostics requested by command-line flags, and leaves functions finalized and lowered for later emission. It also protects later stages by ordering passes around constraints called out in comments, such as branch fixup before final ordering, `FinalizeFunctions` before frame optimization, and `InstructionLowering` after analyses that require CFG/instruction fidelity.

## Risks
Pass order is a correctness boundary. Moving passes can break CFG/instruction synchronization, branch ranges, debug/CFI updates, or assumptions about finalized code. Some options are architecture-specific and must stay guarded. CFG verification is optional, so invalid intermediate states may only surface later unless `-verify-cfg` is enabled. Diagnostic printing and graph dumping iterate all functions after passes and can be expensive. Profile-derived optimizations depend on earlier profile ingestion quality.

## Test/Build Signals
Tests should verify pass registration order under representative x86, AArch64, RISC-V, relocation, instrumentation, and hugify configurations; error propagation from failed passes; `-verify-cfg` fatal errors; pass-specific printing/dot dumping; and late-stage constraints around finalization, branch relaxation, frame optimization, lowering, and large-function checks. Build signal is successful compilation and linkage against all registered pass classes and target libraries.
