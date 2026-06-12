# Research: sources/llvm-project/compiler-rt/lib/hwasan/CMakeLists.txt

## Purpose
This CMake file defines how the HWAddressSanitizer runtime is built. It groups runtime sources, C++ operator replacements, preinit objects, headers, compile definitions, static/shared runtimes, alias-mode variants, symbol lists, and the shipped ignorelist resource.

## Important APIs/Data Structures
Key CMake variables include `HWASAN_RTL_SOURCES`, `HWASAN_RTL_CXX_SOURCES`, `HWASAN_RTL_PREINIT_SOURCES`, `HWASAN_RTL_HEADERS`, `HWASAN_DEFINITIONS`, `HWASAN_RTL_CFLAGS`, `HWASAN_DYNAMIC_CFLAGS`, and `HWASAN_DYNAMIC_LIBS`. The main function is `add_hwasan_runtimes(arch use_aliases)`.

## Control Flow
The file first declares source/header sets, appends architecture-specific assembly sources, configures compile flags, and creates object libraries. `add_hwasan_runtimes` then builds static and shared `clang_rt.hwasan` runtimes, optionally with `HWASAN_ALIASING_MODE`. The final loop builds normal runtimes for every supported arch and alias runtimes for x86_64.

## Dependencies
It depends on compiler-rt CMake helpers such as `add_compiler_rt_object_libraries`, `add_compiler_rt_runtime`, `append_list_if`, `add_sanitizer_rt_version_list`, and sanitizer object libraries including interception, common sanitizer, LSan, and UBSan components.

## Integration Points
This file is the build integration point for all HWASan source files in this subset. It also controls whether interceptors and operator new/delete replacement are compiled through definitions like `HWASAN_WITH_INTERCEPTORS` and `HWASAN_REPLACE_OPERATORS_NEW_AND_DELETE`.

## Risks
Architecture-specific source selection is easy to break when adding new targets. Shared-runtime version-script dependencies are carried through a dummy object, so dependency-order regressions can be subtle. Alias-mode x86_64 builds have separate flags and object libraries that must stay in sync with normal builds.

## Test/Build Signals
Primary signals are successful compiler-rt configuration and successful creation of static, shared, C++ and preinit HWASan runtimes for `HWASAN_SUPPORTED_ARCH`. Symbol list generation and resource installation for `hwasan_ignorelist` are also build signals.
