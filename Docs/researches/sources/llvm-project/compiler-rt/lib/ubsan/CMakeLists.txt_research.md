# Research: sources/llvm-project/compiler-rt/lib/ubsan/CMakeLists.txt

## Purpose
This CMake file builds UndefinedBehaviorSanitizer common, standalone, C++ ABI, loop-detection, static, and shared runtime components.

## Important APIs/data structures
It defines `UBSAN_SOURCES`, `UBSAN_LOOP_DETECT_SOURCES`, `UBSAN_STANDALONE_SOURCES`, `UBSAN_CXXABI_SOURCES`, `UBSAN_HEADERS`, compile/link flag variables, dynamic library lists, and object/runtime targets such as `RTUbsan`, `RTUbsan_cxx`, `RTUbsan_standalone`, and `clang_rt.ubsan_standalone`.

## Control flow
The file configures include paths and flags, registers the `ubsan` component, then branches for Apple and non-Apple builds. Non-Apple builds create common, C++ ABI or dummy, loop-detect, optional Windows thunk, standalone static runtimes, and shared runtimes when version scripts are available. Apple builds assemble object libraries and shared runtime with weak symbols.

## Dependencies
It depends on compiler-rt CMake helpers, sanitizer common/interception/symbolizer object libraries, optional C++ ABI libraries, unwinder libraries, platform libraries such as `dl`, `pthread`, `rt`, `log`, and version-script support.

## Integration points
The produced UBSan runtimes are linked by Clang sanitizer modes and reused by other sanitizer runtimes such as TySan and TSan tests on Apple.

## Risks
Platform branches are complex; target naming, weak symbols, version scripts, and C++ ABI availability must stay synchronized. The non-Apple C++ dummy target avoids missing ABI libraries but can hide absent C++ diagnostics if misconfigured.

## Test/build signals
CMake should generate runtime targets for supported architectures. Shared-runtime builds validate version scripts and exported symbols; static builds validate object library composition.
