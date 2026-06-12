# Research: sources/llvm-project/bolt/include/bolt/Rewrite/BinaryPassManager.h

## Purpose

`BinaryPassManager.h` declares a small manager for running BOLT binary-function analyses and optimizations. It provides the sequencing layer between command-line option decisions and concrete `BinaryFunctionPass` execution over a `BinaryContext`.

## Important APIs and Data Structures

- `BinaryFunctionPassManager` owns a `BinaryContext &BC`.
- `Passes` is a vector of `(Run, unique_ptr<BinaryFunctionPass>)` pairs, preserving registration order and per-pass enablement.
- `registerPass(Pass, Run)` registers an option-controlled pass.
- `registerPass(Pass)` registers an always-run pass.
- `runPasses()` executes registered enabled passes.
- `runAllPasses(BinaryContext &BC)` builds and runs the standard BOLT pass pipeline.
- `TimerGroupName` and `TimerGroupDesc` expose timing-group metadata.

## Control Flow

Clients construct the manager with a binary context, register passes in desired order, and call `runPasses()`. Each pass is skipped or run according to the stored boolean. `runAllPasses()` is the higher-level entry point for BOLT's implemented optimization pipeline.

## Dependencies

The header depends on `bolt/Passes/BinaryPasses.h`, `BinaryContext`, LLVM `Error`, and standard ownership containers.

## Integration Points

`RewriteInstance::runOptimizationPasses()` is the natural consumer of this manager. Individual passes operate on `BinaryFunction` objects and rely on profile, CFG, relocation, and layout state prepared earlier in the rewrite pipeline.

## Risks

Pass order is semantically important; moving a pass can invalidate assumptions about CFG form, profile availability, branch relaxation, or layout. A pass registered with a stale boolean will silently not run. Since the manager owns passes, callers must not keep raw pass pointers beyond registration.

## Test and Build Signals

Build signals include compilation of pass registration and linking of pass implementations. Behavioral signals include expected pass timing output, enabled passes running in registration order, disabled passes being skipped, and `runAllPasses()` producing valid optimized functions for representative binaries.
