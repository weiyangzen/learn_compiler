# Research: sources/llvm-project/bolt/lib/Passes/PAuthGadgetScanner.cpp

## Purpose

`PAuthGadgetScanner.cpp` implements a pointer-authentication gadget scanner, currently aimed at AArch64-hardened code while keeping most logic target-neutral. It analyzes whether registers used by returns, indirect calls/branches, tail calls, signing instructions, and authentication outputs are sufficiently protected. It reports non-protected returns/calls, unsafe tail-call link-register state, signing oracles, authentication oracles, and generic analysis-quality warnings.

## Important APIs/Data Structures

The file is organized under `llvm::bolt::PAuthGadgetScanner`. `TrackedRegisters` maps selected physical registers to compact indices for detailed reporting. `SrcState` tracks `SafeToDerefRegs`, `TrustedRegs`, and last instructions writing tracked registers. `DstState` tracks `CannotEscapeUnchecked` and first instructions leaking tracked registers.

`SrcSafetyAnalysis` and `DstSafetyAnalysis` are abstract base classes. Each has a dataflow implementation (`DataflowSrcSafetyAnalysis`, `DataflowDstSafetyAnalysis`) for functions with CFGs and a simplified CFG-unaware implementation (`CFGUnawareSrcSafetyAnalysis`, `CFGUnawareDstSafetyAnalysis`) for linear instruction streams. `CFGUnawareAnalysis` stores temporary state annotations on instructions.

Detector functions include `shouldReportReturnGadget`, `shouldReportUnsafeTailCall`, `shouldReportCallGadget`, `shouldReportSigningOracle`, and `shouldReportAuthOracle`. `FunctionAnalysisContext` runs detectors and optional detailed second passes, producing `FunctionAnalysisResult` diagnostics. `Analysis::runOnFunctions` is the pass entry point.

## Control Flow

`Analysis::runOnFunctions` runs `runOnFunction` over every binary function with unique allocator IDs, stores diagnostics under a mutex, then prints reports in binary-function order. `FunctionAnalysisContext::run` first calls `findUnsafeUses`, handles simple reports, optionally reruns source analysis with tracked registers to attach clobbering details, then repeats the pattern for unsafe definitions/authentication oracles using destination analysis.

Source analysis is forward. It starts entry blocks with target-provided trusted live-in registers, merges predecessor states by intersection, pessimistically initializes unreachable blocks, marks clobbered registers unsafe, marks authenticated/materialized/safely-derived registers safe, and tracks last clobbering instructions for detailed reports. It feeds detectors that checks return targets, tail-call trusted live-ins, indirect branch/call destinations, and signing operands.

Destination analysis is backward. It starts successor-less blocks with all registers unsafe for unchecked escape, treats traps as terminating all oracle paths, resets registers that leak through uses/calls, marks checked branch/return destinations, checked authentication sequences, safe address arithmetic, and constant overwrites as protected, and tracks first leaking instructions for detailed reports. It feeds the authentication-oracle detector unless `auth-traps-on-failure` makes that analysis unnecessary.

CFG-unaware analyses process raw function instructions and reset state at labels or control-flow instructions, providing conservative behavior when BOLT did not reconstruct a CFG.

## Dependencies

The file includes `PAuthGadgetScanner.h`, `ParallelUtilities.h`, `DataflowAnalysis.h`, `CommandLineOpts.h`, LLVM STL extras, small sets, MC instructions, format support, and `<memory>`. It relies on `MCPlusBuilder` target hooks for pointer-authentication semantics: trusted live-in registers, authenticated written registers, signed registers, materialized addresses, address arithmetic, auth-checking sequences, indirect branch destinations, return destinations, traps, register aliases, clobbers, and instruction printing.

## Integration Points

The scanner is a `BinaryFunctionPass` analysis that does not rewrite code. It integrates with BOLT's generic `DataflowAnalysis` framework when CFGs exist and uses instruction annotations for CFG-unaware state storage. It consumes detector enablement masks from `opts::GadgetKindBitmask` and `GS_PTRAUTH_*` flags. Reports are printed to `outs()` with function names, basic-block names when available, addresses, offending instructions, and optional related clobbering/leaking instruction lists.

## Risks

Analysis precision depends on CFG reconstruction and target hook accuracy. The file explicitly warns about unreachable or imprecise CFG regions and uses pessimistic states where control flow is uncertain. Register alias handling is subtle: safe subregisters do not imply safe superregisters. Authentication behavior changes with `auth-traps-on-failure`; if the hardware/runtime assumption is wrong, auth-oracle reporting can be suppressed incorrectly. CFG-unaware mode is conservative but may still miss computed-label patterns involving arithmetic. Detailed diagnostics are best-effort and require a second analysis pass.

## Test/Build Signals

Primary signals are printed `GS-PAUTH:` diagnostics with issue kind, function, optional basic block, address, instruction, and optional clobbering/leakage details. Tests should cover CFG and CFG-unaware functions, unreachable-BB warnings, protected and unprotected returns, indirect calls/branches, tail-call LR checks including ELF entry suppression, signing oracle detection, auth oracle detection with and without `auth-traps-on-failure`, checker sequences, safe address arithmetic, trap behavior, register aliasing, and deterministic related-instruction printing.

