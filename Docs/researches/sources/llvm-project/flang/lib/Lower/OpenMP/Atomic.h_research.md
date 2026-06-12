# Research: sources/llvm-project/flang/lib/Lower/OpenMP/Atomic.h

## Purpose
`Atomic.h` declares the OpenMP atomic lowering entry point used by Flang lowering. It isolates consumers from the implementation details in `Atomic.cpp` by forward-declaring required compiler objects and exposing only `lowerAtomic`.

## Important APIs/Data Structures
- Declares `Fortran::lower::omp::lowerAtomic(AbstractConverter &, SymMap &, semantics::SemanticsContext &, pft::Evaluation &, const parser::OpenMPAtomicConstruct &)`.
- Forward declarations cover `AbstractConverter`, `SymMap`, `pft::Evaluation`, `parser::OpenMPAtomicConstruct`, and `semantics::SemanticsContext`.
- The header does not define data structures; it is a narrow interface boundary for atomic construct lowering.

## Control Flow
There is no executable control flow in this header. Its role is compile-time wiring: callers include it, pass the current converter, symbol map, semantic context, PFT evaluation, and parser atomic construct, and the implementation emits MLIR/FIR operations.

## Dependencies
The header intentionally avoids including heavyweight parser, semantic, and lowering headers. It depends only on namespace and class forward declarations plus include guards.

## Integration Points
OpenMP construct lowering code can call `lowerAtomic` without depending on `Atomic.cpp` internals. The function signature shows that atomic lowering needs both syntactic analysis from the parser construct and lowering state from the converter/symbol map/evaluation.

## Risks
Because this is a narrow declaration header, the main risks are ABI/API churn and stale forward declarations. Any signature change must be reflected at all call sites and in `Atomic.cpp`.

## Test/Build Signals
Header correctness is validated by compiling any translation unit that includes it and calls `lowerAtomic`. There are no standalone runtime tests for this file; failures would appear as C++ compile or link errors if declarations and definitions diverge.
