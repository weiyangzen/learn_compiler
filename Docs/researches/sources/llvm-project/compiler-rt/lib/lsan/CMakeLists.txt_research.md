# Research: sources/llvm-project/compiler-rt/lib/lsan/CMakeLists.txt

## Purpose

`lsan/CMakeLists.txt` builds LeakSanitizer common objects and, when enabled, the standalone LSan runtime. It defines source/header sets, flags, object-library composition, and platform-specific runtime shape.

## Important APIs and Data Structures

The file defines `LSAN_CFLAGS`, `LSAN_COMMON_SOURCES`, `LSAN_SOURCES`, `LSAN_HEADERS`, and `LSAN_SRC_DIR`. It creates `RTLSanCommon` and conditionally the `lsan` component plus `clang_rt.lsan`.

## Control Flow

CMake configures common flags with RTTI disabled and optional `-Wno-format`, builds `RTLSanCommon` for supported architectures even when standalone LSan is unavailable, then, if `COMPILER_RT_HAS_LSAN`, builds a shared runtime on Apple or static per-arch runtimes elsewhere.

## Dependencies

The build depends on sanitizer common CMake helpers, platform support variables, `RTInterception`, sanitizer common object libraries, coverage and symbolizer objects, and weak-symbol link flags on Apple.

## Integration Points

ASan and HWASan can reuse `RTLSanCommon` even without standalone LSan. Standalone LSan links allocator, interceptors, platform, thread, common, coverage, and symbolizer pieces.

## Risks

Object-library ordering and platform-specific shared/static decisions matter for sanitizer runtime linking. Apple weak-symbol handling is distinct. Omitting `RTLSanCommon` when standalone LSan is disabled would break other sanitizers that reuse common leak detection.

## Test/Build Signals

Signals include successful creation of `RTLSanCommon.<arch>` and, when enabled, `clang_rt.lsan` with expected object-library dependencies and C flags.
