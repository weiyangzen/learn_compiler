# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/CMakeLists.txt

## Purpose
Configures the core TSan runtime, C++ operator runtime, preinit object, dynamic runtime, symbols, platform sources, and Go runtime check.

## Important APIs/Data Structures
Important build lists are `TSAN_SOURCES`, `TSAN_CXX_SOURCES`, `TSAN_PREINIT_SOURCES`, `TSAN_HEADERS`, `TSAN_RTL_CFLAGS`, dynamic link libs, and `TSAN_RUNTIME_LIBRARIES`.

## Control Flow
The script derives runtime flags, appends platform-specific sources and assembly, builds shared runtime on Apple, builds static plus shared runtimes per supported arch elsewhere, adds `tsan_cxx`, emits sanitizer symbol targets, and wires `GotsanRuntimeCheck` for selected arches.

## Dependencies
Depends on compiler-rt CMake helpers, sanitizer common/interception/ubsan object libraries, platform assembly files, Blocks/libdispatch flags when enabled, and Go build script.

## Integration Points
This is the central build integration point for all TSan runtime source files in `rtl` and selected Go validation.

## Risks
Architecture cases must stay aligned with available assembly sources. Dynamic flags remove `-fPIE`; Apple SDK minimum is enforced. Missing object libraries or unsupported arch names affect target generation.

## Test/Build Signals
Build signals are `clang_rt.tsan`, `clang_rt.tsan_cxx`, dynamic `clang_rt.tsan`, symbol targets, and `GotsanRuntimeCheck` where configured.
