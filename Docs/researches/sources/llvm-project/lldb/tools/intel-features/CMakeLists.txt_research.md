# Research: sources/llvm-project/lldb/tools/intel-features/CMakeLists.txt

## Purpose

`CMakeLists.txt` controls building the optional `lldbIntelFeatures` plugin library and currently gates the Intel MPX feature.

## Important APIs and Data Structures

- `LLDB_BUILD_INTEL_MPX` option controls MPX inclusion and defaults to ON.
- Linux MPX builds add `intel-mpx`, link `lldbIntelMPX`, and define `BUILD_INTEL_MPX` for `cli-wrapper.cpp`.
- `add_lldb_library(lldbIntelFeatures SHARED ...)` creates the loadable plugin library.

## Control Flow

CMake exits early if all features are disabled or if no feature preprocessor defines were produced. When MPX is enabled on Linux, it adds the subdirectory, sets compile flags, builds the wrapper shared library, links feature libraries, and installs the shared object under `lib${LLVM_LIBDIR_SUFFIX}`.

## Dependencies

Depends on LLDB CMake macros, the Linux system-name check, and the `intel-mpx` subdirectory target.

## Integration Points

Produces the `liblldbIntelFeatures.so` loaded by LLDB through `plugin load`; `cli-wrapper.cpp` then registers feature commands.

## Risks

The README says the option defaults to ON while wording says excluded, so documentation/build intent can be confusing. Non-Linux builds silently skip MPX and may return without producing a plugin. `LIST(APPEND FEATURE_LIBS ${FEATURE_LIBS} lldbIntelMPX)` duplicates the current list while appending.

## Test and Build Signals

Build signals are presence or absence of `lldbIntelFeatures` based on feature flags, correct `BUILD_INTEL_MPX` define, and successful install. Runtime signal is successful `plugin load liblldbIntelFeatures.so`.
