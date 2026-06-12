# Research: sources/llvm-project/lldb/unittests/Target/Inputs/AndroidModule.c

## Purpose
This C fixture builds the Android shared-library input used by module-location and symbol-file tests. It provides one default-visible function and one hidden function.

## Important APIs/Data Structures
The exported declarations are `int boom(void)` and hidden `int boom_hidden(void)` with `__attribute__((visibility("hidden")))`. Comments document building with `aarch64-linux-android29-clang`, generating Breakpad symbols, copying an unstripped shared object, and stripping the deployed `.so`.

## Control Flow
`boom` returns `47`; `boom_hidden` returns `48`. The behavioral logic is trivial; the distinction between stripped module symbols and unstripped/Breakpad symbol files is the fixture's purpose.

## Dependencies
The intended build depends on Android AArch64 Clang, linker build IDs, `dump_syms`, and `llvm-strip`. The tests consume the generated `.so`, `.unstripped.so`, and `.sym` artifacts, not this source directly at runtime.

## Integration Points
Generated artifacts support `LocateModuleCallbackTest`, which checks cached modules, symbol files, Breakpad symbol files, UUID matching, and hidden-symbol discovery.

## Risks
Changing visibility or function names breaks tests that distinguish stripped and unstripped symbol lookup. Changing compiler/linker options can alter UUID, build ID, object size, and cache expectations.

## Test/Build Signals
Signals are successful generation of `AndroidModule.so`, `AndroidModule.unstripped.so`, and `AndroidModule.so.sym`, plus tests finding `boom` in stripped modules and `boom_hidden` only when symbols are available.
