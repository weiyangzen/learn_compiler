# Research: sources/llvm-project/flang/unittests/Evaluate/folding.cpp

## Purpose
This standalone test validates two folding behaviors: retrieving scalar constants through different expression type erasures, and respecting target subnormal-flushing settings when invoking host runtime wrappers.

## Important APIs/Data Structures
- `GetScalarConstantValue<T>()` extracts typed constants from `Expr<T>`, `Expr<SomeKind<...>>`, and `Expr<SomeType>`.
- `AllIntrinsicTypes` drives templated coverage across intrinsic categories/kinds.
- `HostRuntimeWrapper` and `GetHostRuntimeWrapper()` access host math implementations for folding.
- `FoldingContext` carries diagnostics, defaults, intrinsic table, target characteristics, language features, and temporary names.
- `TargetCharacteristics::set_areSubnormalsFlushedToZero()` controls subnormal handling.

## Control Flow
`RunOnTypes` applies `TestGetScalarConstantValue` to every intrinsic type tuple member. `TestHostRuntimeSubnormalFlushing()` builds two folding contexts, one flushing subnormals and one preserving them, calls the host `log` wrapper on a known subnormal `REAL(4)`, and checks the results differ as expected.

## Dependencies
The file includes Evaluate call/expression/fold/intrinsics headers, the local `lib/Evaluate/host.h`, and the shared nongtest harness. It depends on host `float` being the representation for Flang `REAL(4)`.

## Integration Points
This protects constant folding paths used during semantic analysis and compile-time intrinsic evaluation. The target-characteristic test connects frontend target modeling to host-assisted folding.

## Risks
The host runtime check is platform-sensitive and explicitly fails if `REAL(4)` is not represented by host `float` or if the `log` wrapper is unavailable. Libc differences are handled with a tolerance but still influence the expected shape.

## Test/Build Signals
Built by `Evaluate/CMakeLists.txt` as `folding`. Passing confirms constant extraction through type erasure and target-aware host runtime folding behavior.
