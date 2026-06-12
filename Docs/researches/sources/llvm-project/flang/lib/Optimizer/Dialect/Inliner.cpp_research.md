# Research: sources/llvm-project/flang/lib/Optimizer/Dialect/Inliner.cpp

## Purpose
This file provides FIR dialect hooks for MLIR inlining legality. The policy is intentionally controlled by a command-line option rather than operation-specific legality checks.

## Important APIs and Data Structures
- `aggressivelyInline` is the `llvm::cl::opt<bool>` exposed as `-inline-all`.
- `fir::canLegallyInline(mlir::Operation *, mlir::Region *, bool, mlir::IRMapping &)` answers call-into-region legality.
- `fir::canLegallyInline(mlir::Operation *, mlir::Operation *, bool)` answers operation-into-operation legality.

## Control Flow
Both FIR inliner hooks ignore their operation, region, legality, and mapping arguments and simply return the value of `aggressivelyInline`. The default is false, so FIR inlining is disabled unless `-inline-all` is passed.

## Dependencies
The file depends on `FIRDialect.h` for hook declarations and LLVM command-line support for the option definition.

## Integration Points
MLIR's inliner queries these hooks through the FIR dialect inliner interface. The `-inline-all` flag changes pass behavior globally for FIR operations using these hooks.

## Risks
- The policy is coarse: enabling the flag permits all queried FIR inlining without checking operation-specific legality.
- The default false can surprise tests or pipelines expecting standard inliner behavior.
- Since arguments are ignored, future FIR operation constraints must be implemented here before using selective inlining safely.

## Test/Build Signals
Build coverage is the FIR dialect library compile. Behavioral tests should run an MLIR inlining pipeline with and without `-inline-all` and confirm FIR calls are inlined only when the flag is enabled.
