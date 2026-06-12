# Research: sources/llvm-project/bolt/include/bolt/Passes/PAuthGadgetScanner.h

## Purpose
Defines the pointer-authentication gadget scanner pass and its reporting model. It detects unsafe uses or definitions around AArch64 pointer-authenticated values and emits diagnostics with optional detailed evidence.

## Important APIs/Data Structures
The `PAuthGadgetScanner` namespace contains `GadgetKind`, `Diagnostic` subclasses, `ExtraInfo` subclasses (`ClobberingInfo`, `LeakageInfo`), `PartialReport<T>`, `FinalReport`, `FunctionAnalysisResult`, `FunctionAnalysisContext`, and pass class `Analysis`.

## Control Flow
A function analysis first computes safety state, finds gadget diagnostics as partial reports, reruns or augments analyses to collect extra details for requested registers, handles simple reports, and stores final diagnostics. The pass runs this per function and collects results with a mutex.

## Dependencies
Depends on BOLT binary/instruction references, `MCInstUtils`, `BinaryPasses.h`, command-line gadget detector bitmasks, raw output streams, and shared ownership for immutable diagnostics.

## Integration Points
Integrates as the `pauth-gadget-scanner` binary-function pass. It consumes pointer-auth instruction semantics and produces user-facing diagnostics rather than code transformations.

## Risks
False positives and false negatives depend on safety-analysis precision. The two-phase report lifecycle must keep immutable diagnostic data consistent while replacing requested details with final extra info.

## Test/Build Signals
Signals include diagnostics with correct issue kinds and instruction locations, optional clobbering/leakage details when requested, detector bitmask filtering, and thread-safe aggregation under parallel execution.
