# Research: sources/llvm-project/compiler-rt/include/xray/xray_interface.h

## Purpose

`xray_interface.h` defines XRay's public runtime control ABI for installing handlers, patching instrumentation sleds, querying function/object IDs, and initializing XRay data structures.

## Important APIs/Data Structures

Important types are `enum XRayEntryType` and `enum XRayPatchingStatus`. Handler APIs include `__xray_set_handler()`, `__xray_set_handler_arg1()`, custom and typed event handlers, and their removal functions. Patching APIs include whole-program, per-object, and per-function patch/unpatch calls. Query helpers include function address, max function ID, object count, ID pack/unpack, event type registration, and `__xray_init()`.

## Control Flow

Users install one or more handlers, patch instrumentation points with `__xray_patch()` or narrower patch calls, receive callbacks when instrumented sleds execute, then unpatch and remove handlers when tracing is no longer desired. The init call can be used when preinit is disabled or when initialization timing must be explicit.

## Dependencies

The header depends on C/C++ standard size and integer headers and must stay synchronized with LLVM's assembler-printer sled-kind enum.

## Integration Points

Compiler-generated XRay sleds call through runtime handler state described here. Logging implementations in `xray_log_interface.h` build on these handler and patching APIs.

## Risks

Handlers must tolerate spurious calls after replacement/removal and must not themselves be XRay-instrumented or indirectly call instrumented code in a cycle. Address query functions return zero on error even though zero may be a valid address on some systems. Packed IDs truncate high bits if inputs exceed reserved fields.

## Test/Build Signals

Build signals are inclusion by C/C++ XRay users and runtime implementations. Runtime signals include successful handler installation, patch status transitions, callbacks for entry/exit/tail/custom/typed events, correct object-scoped patching, and stable ID packing/unpacking.
