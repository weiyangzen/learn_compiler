# Research: sources/llvm-project/compiler-rt/cmake/Modules/SanitizerUtils.cmake

## Purpose
This module provides sanitizer-specific CMake helpers for exported symbol lists, weak symbol linker flags, and version scripts. It bridges built sanitizer runtime targets with generated metadata consumed by linkers and installation.

## Important APIs/Data Structures
The public macros/functions are `add_sanitizer_rt_symbols(name ...)`, `add_weak_symbols(libname link_flags)`, and `add_sanitizer_rt_version_list(name ...)`. It defines `SANITIZER_GEN_DYNAMIC_LIST` as the Python generator script under `lib/sanitizer_common/scripts` and chooses `SANITIZER_NM` from `CMAKE_NM` or `nm`.

## Control Flow
`add_sanitizer_rt_symbols` iterates over requested architectures, expects runtime targets named `<name>-<arch>`, invokes `gen_dynamic_list.py` on each target file, emits `<target>.syms`, installs it to the architecture-specific compiler-rt install directory, and optionally attaches the generated target to a parent target. `add_weak_symbols` reads `weak_symbols.txt` for a sanitizer library and appends `-Wl,-U,<symbol>` flags. `add_sanitizer_rt_version_list` generates a version-list file from target libraries and extra symbol inputs.

## Dependencies
The module includes `CompilerRTUtils` for install directory resolution. It requires `Python3_EXECUTABLE`, `nm`, target files from sanitizer runtime builds, and the dynamic-list script.

## Integration Points
Sanitizer runtime CMake files call these helpers when building shared libraries or platform-specific runtime variants. Generated symbol files are installed next to compiler-rt runtime libraries.

## Risks
Target naming conventions are hard-coded. Missing or stale `weak_symbols.txt` content changes Darwin link behavior. The generator reads compiled binaries, so failures can happen late in the build after the runtime target has linked.

## Test/Build Signals
Signals include `<name>-<arch>-symbols` and `<name>-version-list` custom targets, `.syms` and `.vers` outputs, and install rules for generated symbol files. Generator failures usually mention `gen_dynamic_list.py` or the selected `nm` executable.
