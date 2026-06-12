# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_coverage_win_runtime_thunk.cpp

## Purpose
This Windows thunk source provides weak-function registration needed when sanitizer coverage lives in a DLL or thunk runtime.

## Important APIs/data structures
When `SANITIZER_DYNAMIC_RUNTIME_THUNK` or `SANITIZER_STATIC_RUNTIME_THUNK` is defined, the file imports sanitizer Windows definitions and thunk interception helpers, defines `INTERFACE_WEAK_FUNCTION(Name)` as `REGISTER_WEAK_FUNCTION(Name)`, and includes `sanitizer_coverage_interface.inc`. It also defines `__sanitizer::ForceWholeArchiveIncludeForSanCov`.

## Control flow
The included interface manifest expands weak coverage functions into registration directives. The explicit external function has no operational body; it exists to make the Visual C++ linker include the object and process directive sections.

## Dependencies
The file depends on Windows sanitizer thunk configuration macros, `sanitizer_win_defs.h`, `sanitizer_win_thunk_interception.h`, and the coverage interface manifest.

## Integration points
Windows sanitizer runtime thunk builds include this object so application modules can resolve or override coverage weak callbacks when the sanitizer runtime is not statically embedded in the same object set.

## Risks
If the linker drops this object, weak coverage callback registration can be absent. The file intentionally registers only weak functions; strong coverage exports are handled elsewhere.

## Test/build signals
Signals include Windows dynamic/static runtime thunk builds, link tests with coverage-instrumented application modules, and checks that weak coverage hooks resolve through the thunk layer.
