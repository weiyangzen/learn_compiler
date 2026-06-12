# Research: sources/gcc/libgomp/testsuite/libgomp.oacc-c-c++-common/routine-nohost-2_2.c

## Purpose
Standalone OpenACC runtime/compiler test. It checks `#pragma acc routine` lowering, callability on the device, and clause-specific behavior such as gang/worker/vector/nohost handling. Most of the observable behavior is driven by OpenACC directives embedded directly in the translation unit.

## Important APIs/Data Structures
- OpenACC directive sites: `#pragma acc routine nohost`.
- Defined entry points/helpers: `f1`.
- Important state/macros: `return 2 * x;`.

## Control Flow
The file is organized around helper entry points `f1`. Across those bodies it uses 1 OpenACC pragma site(s), 0 loop construct(s), and 0 explicit assertion/abort check(s), so control flow is mostly a sequence of setup, offload, and postcondition validation steps.

## Dependencies
- The file has no explicit sibling-source dependency in the listed set; it mainly depends on the OpenACC compiler/runtime selected by the test harness.

## Integration Points
- OpenACC directive integration: `routine`.
- Harness integration: `{ dg-skip-if "" { *-*-* } }`.

## Risks
- The behavior is target-sensitive and already guarded by skip/runtime-device logic; host fallback, shared-memory mode, or accelerator selection can change the observed path.
- Weak/nohost routing depends on linker behavior and offload routine registration; target differences can flip whether a symbol is callable on the device.

## Test/Build Signals
- `{ dg-skip-if "" { *-*-* } }`
- Static signal summary: 1 function definition(s), 1 OpenACC pragma site(s), 0 explicit assertion/abort check(s).
