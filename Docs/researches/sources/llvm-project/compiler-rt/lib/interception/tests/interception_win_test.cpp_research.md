# Research: sources/llvm-project/compiler-rt/lib/interception/tests/interception_win_test.cpp

## Purpose

`interception_win_test.cpp` tests Windows function patching, trampoline generation, PE export lookup, and instruction-size decoding used by `interception_win.cpp`.

## Important APIs and Data Structures

Important fixtures include raw x86/x64 identity functions, patchable and unpatchable code byte arrays, `FunctionPrefixKind`, `TestOverrideFunction`, `IdentityFunction`, `InterceptorFunction`, and the `InstructionSizeData` table. Tests call `OverrideFunctionWithDetour`, `OverrideFunctionWithRedirectJump`, `OverrideFunctionWithHotPatch`, `OverrideFunctionWithTrampoline`, `OverrideFunction`, `InternalGetProcAddress`, `SetErrorReportCallback`, and `TestOnlyGetInstructionSize`.

## Control Flow

Helpers allocate executable memory, install optional padding/hot-patch/detour prefixes, verify baseline function behavior, patch the function to call `InterceptorFunction`, and then verify both redirected and original trampoline calls. Other tests verify repeated patch rejection, unsupported instruction reporting, empty export handling, and instruction-size table coverage.

## Dependencies

The file depends on Windows APIs, GoogleTest, non-debug Windows builds, non-ARM64 test gating, and raw machine-code sequences matching x86 or x64 conventions.

## Integration Points

It directly validates the strategy-specific functions exposed by `interception_win.h` and the instruction decoder used when sanitizer runtimes intercept CRT/DLL functions.

## Risks

Tests are architecture-specific and disabled for debug or ARM64. Raw instruction fixtures can become stale relative to decoder changes. Executable memory allocation and page protection behavior depend on Windows runtime policy.

## Test/Build Signals

Signals include passing patching tests across detour, redirect, hot patch, trampoline, generic override, repeated patching, unsupported-instruction diagnostics, PE export lookup, and the full instruction-size table.
