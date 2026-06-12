# Research: sources/llvm-project/flang/include/flang/Support/Timing.h

## Purpose
Declares a Flang-specific timing output strategy for MLIR timing managers.

## Important APIs/Data Structures
`createTimingFormatterText(llvm::raw_ostream &os)` returns a `std::unique_ptr<mlir::OutputStrategy>` that renders captured timings in plain text.

## Control Flow
No implementation appears here. Callers create the strategy and pass it to an MLIR `TimingManager`.

## Dependencies
Depends on `mlir/Support/Timing.h`; the signature also uses `llvm::raw_ostream`.

## Integration Points
Used by frontend/tool drivers that enable timing output for Flang/MLIR pipelines.

## Risks
Output format stability matters for tests or scripts parsing timing output. The header relies on MLIR timing APIs remaining compatible.

## Test/Build Signals
Build coverage comes from driver code using timing. Tests can enable timing and check that plain-text output is produced without crashing.
