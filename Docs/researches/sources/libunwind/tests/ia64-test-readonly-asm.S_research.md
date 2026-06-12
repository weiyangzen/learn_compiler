# Research: sources/libunwind/tests/ia64-test-readonly-asm.S

## Purpose
Provides a tiny IA-64 call stub that loads a function descriptor from memory and returns with explicit preserved state, useful for readonly or descriptor-based unwind tests.

## Important APIs/Data Structures
- The file is mostly declarative and does not define a large API surface.

## Control Flow
The file has little explicit runtime branching; its main effect is to provide declarations or build-time data consumed elsewhere.

## Dependencies
- The file has minimal direct dependencies beyond the default compiler/toolchain for its language.

## Integration Points
- Exports `test_func`, which expects an IA-64 function descriptor pointer in `in0`; it is designed to be called by a higher-level harness.

## Risks
- Heavily architecture-specific behavior means small ABI, calling-convention, or unwind-metadata changes can invalidate assumptions without obvious compile failures.

## Test/Build Signals

