# Research: sources/gcc/libsanitizer/interception/interception_win.cpp

## Purpose
This file implements the Windows interception backend. Unlike the ELF backend, it installs hooks by patching code and import tables at runtime using several fallback techniques.

## Important APIs/data structures
- Hook strategies: `OverrideFunctionWithDetour`, `OverrideFunctionWithRedirectJump`, `OverrideFunctionWithHotPatch`, and `OverrideFunctionWithTrampoline`.
- Public entry points: `OverrideFunction` by address or name, `OverrideImportedFunction`, `InternalGetProcAddress`, `SetErrorReportCallback`, `TestOnlyReleaseTrampolineRegions`, and `TestOnlyGetInstructionSize`.
- `TrampolineMemoryRegion` tracks executable memory pools used to host nearby trampolines on 64-bit Windows.
- Numerous helper routines handle memory protection, instruction decoding, jump emission, padding detection, and trampoline allocation.

## Control flow
The high-level flow is: identify a function address, choose the first viable patching strategy, make the target memory writable, emit jumps or trampolines, and optionally preserve a callable path to the original implementation. Name-based interception iterates over a curated set of important DLLs and uses `InternalGetProcAddress()` to avoid loader-side side effects. Import-table interception walks PE headers to rewrite an IAT slot for one consumer DLL only.

## Dependencies
It depends on `interception.h`, `sanitizer_common/sanitizer_platform.h`, Win32 APIs from `<windows.h>` and `<psapi.h>`, and low-level PE structures such as `IMAGE_DOS_HEADER`, `IMAGE_NT_HEADERS`, `IMAGE_EXPORT_DIRECTORY`, and `IMAGE_IMPORT_DESCRIPTOR`.

## Integration points
This is the runtime backend behind `interception_win.h`. Sanitizer runtimes use it to patch CRT and system allocation or memory APIs early in process startup, and tests can reach its `TestOnly*` helpers.

## Risks
This is the highest-risk file in the subset. It relies on specific machine-code patterns, executable-memory writes, nearby trampoline allocation on x64, and assumptions about compiler-generated prologues. The instruction decoder is intentionally incomplete and reports unknown byte sequences rather than proving safety, so new compiler output or OS binaries can invalidate a hooking path.

## Test/build signals
The file exposes explicit unit-test helpers and emits detailed error reports on unsupported instruction patterns. Build-wise it is compiled as part of `libinterception.la`, and behavior-wise the ordered fallback across multiple hook strategies is a strong sign the code is designed to survive a variety of Windows binary layouts.
