# Research: sources/linux/include/linux/static_call.h

## Purpose
This header defines the public static-call API, which gives function-pointer-like indirection with runtime patching to direct calls or trampolines when supported.

## Important APIs/Data Structures
Important APIs and macros include `DECLARE_STATIC_CALL()`, `DEFINE_STATIC_CALL()`, `DEFINE_STATIC_CALL_NULL()`, `DEFINE_STATIC_CALL_RET0()`, `static_call()`, `static_call_cond()`, `static_call_update()`, `static_call_query()`, `EXPORT_STATIC_CALL*()`, `arch_static_call_transform()`, `static_call_init()`, `static_call_force_reinit()`, and `static_call_text_reserved()`. Important structures include `static_call_mod` and `static_call_tramp_key`.

## Control Flow
The header branches between inline static-call patching, trampoline-only static calls, and a generic function-pointer fallback. Updates write the new function target and, where supported, patch trampolines or call sites under CPU hotplug read locking. Conditional static calls guard null targets while preserving unconditional argument evaluation semantics.

## Dependencies
It depends on CPU hotplug locking, architecture `asm/static_call.h` support, static call types, module support, symbol exporting, and text-patching support when configured.

## Integration Points
Static calls are used in hot paths where a runtime-updatable callback should avoid indirect-call overhead. Module loading, objtool/compiler-plugin site generation, architecture text patching, and export control all integrate through this header.

## Risks
Risks include calling a NULL static call without `static_call_cond()`, prototype mismatches, relying on `RET0` ABI assumptions on unsupported architectures, updating targets too frequently, and failing to reserve or patch text safely.

## Test/Build Signals
Signals include builds for generic fallback, `CONFIG_HAVE_STATIC_CALL`, and `CONFIG_HAVE_STATIC_CALL_INLINE`; module load/unload static-call tests; objtool site table generation; text-patching validation; and null/ret0 behavior tests.
