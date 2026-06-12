# Research: sources/llvm-project/libc/include/dlfcn.yaml

## Purpose
This YAML manifest describes the generated llvm-libc public header `dlfcn.h`.

## Important APIs/Data Structures
It declares standards `posix`, types `Dl_info`, functions `RTLD_DI_LMID`, `RTLD_DI_LINKMAP`, `RTLD_DI_CONFIGADDR`, `RTLD_DI_SERINFO`, `RTLD_DI_SERINFOSIZE`, `RTLD_DI_ORIGIN`, `RTLD_DI_PROFILENAME`, `RTLD_DI_PROFILEOUT`, `RTLD_DI_TLS_MODID`, `RTLD_DI_TLS_DATA`, `RTLD_DI_PHDR`, `RTLD_DI_MAX`, objects none declared directly, macros/enums `RTLD_LAZY`, `RTLD_NOW`, `RTLD_GLOBAL`, `RTLD_LOCAL`, `RTLD_BINDING_MASK`, `RTLD_NOLOAD`, `RTLD_DEEPBIND`, `RTLD_NODELETE`, `RTLD_NEXT`, `RTLD_DEFAULT`, `1`. Header template: `default generated template`.

## Control Flow
During CMake configuration, `add_header_macro`/`add_gen_header` consumes this manifest, combines it with any template, and emits a public header containing the listed declarations gated by standards metadata.

## Dependencies
Dependencies are not encoded directly as C/C++ includes here; they are provided by the surrounding `include/CMakeLists.txt` target for the same header and by any template named in `header_template`.

## Integration Points
The manifest is part of llvm-libc's generated-header pipeline, bridging declarative API metadata with concrete installed headers used by libc clients and implementation code.

## Risks
Manifest drift can omit declarations, attach them to the wrong standard, or require CMake dependencies that are not listed in the build file. Template-backed headers must keep placeholders aligned with generated public API insertion points.

## Test/Build Signals
Successful generated-header build is the first signal. Header tests should include the produced header under the intended standards modes and compile references to representative listed functions, types, macros, and objects.
