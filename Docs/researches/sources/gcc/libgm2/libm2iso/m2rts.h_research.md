# Research: sources/gcc/libgm2/libm2iso/m2rts.h

## Purpose
This header exposes the native C/C++ interface to the Modula-2 runtime system module `M2RTS`. It is the narrow contract that lets wrapper code register modules, request dependencies, construct/deconstruct runtime modules, and trigger fatal runtime halts.

## Important APIs/data structures
- Macro constant: `DEFAULT_RUNTIME_MODULE_OVERRIDE`.
- Callback types: `proc_con` for init/fini handlers and `proc_dep` for dependency registration hooks.
- Registration and dependency APIs: `m2iso_M2RTS_RequestDependant`, `m2iso_M2RTS_RegisterModule`, `m2pim_M2RTS_RegisterModule`, `M2RTS_RegisterModule`.
- Lifecycle APIs: `m2iso_M2_M2RTS_init`, `m2iso_M2RTS_ConstructModules`, `m2iso_M2RTS_Terminate`, `m2iso_M2RTS_DeconstructModules`.
- Fatal error API: `m2iso_M2RTS_HaltC` marked `noreturn`.

## Control flow
The header itself has no executable logic. Its influence is architectural: wrappers define constructor functions that call one of the `RegisterModule` entry points, and runtime startup later uses the registered callbacks to initialize dependencies and modules in order. `HaltC` provides the standard native escape hatch for unrecoverable runtime violations.

## Dependencies
- Requires a C++-capable compiler because declarations are wrapped with `extern "C"`.
- Must stay synchronized with the Modula-2 declaration referenced in the comment for `DEFAULT_RUNTIME_MODULE_OVERRIDE`.

## Integration points
- Included by almost every listed native bridge source: `KeyBoardLEDs.cc`, `ErrnoCategory.cc`, `RTco.cc`, `wrapclock.cc`, `wraptime.cc`, and `CFileSysOp.cc`.
- Bridges both ISO and PIM runtime registration paths.
- Encodes the runtime-module ordering override string shared with compiler/runtime option handling.

## Risks
- ABI drift between this header and the underlying Modula-2/runtime implementation would break module registration or startup ordering.
- The override string is policy-critical but hard-coded; inconsistencies with compiler-side expectations are easy to miss.
- There are no include guards in the shown file, so repeated inclusion relies on external discipline or prior preprocessing setup.

## Test/build signals
- Successful native wrapper builds demonstrate that the declaration surface is sufficient and consistent.
- Runtime startup/link tests validate that constructor-based registration and lifecycle callbacks resolve correctly.
- Any signature mismatch would typically surface as link errors or runtime crashes in module construction.
