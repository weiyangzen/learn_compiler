# Research: sources/llvm-project/compiler-rt/lib/builtins/CMakeLists.txt

## Purpose
This CMake file defines compiler-rt builtins library construction across generic, architecture-specific, Darwin, standalone, libatomic, and CRT object configurations.

## Important APIs/Data Structures
Major source lists include `GENERIC_SOURCES`, `BF16_SOURCES`, `GENERIC_TF_SOURCES`, x86, ARM/Thumb, AArch64, LoongArch, MIPS, PowerPC, RISC-V, WASM, VE, and other architecture-specific lists. Important options include `COMPILER_RT_BUILTINS_ENABLE_PIC`, `COMPILER_RT_BUILTINS_HIDE_SYMBOLS`, `COMPILER_RT_EXCLUDE_ATOMIC_BUILTIN`, `COMPILER_RT_LIBATOMIC_USE_PTHREAD`, `COMPILER_RT_ENABLE_SOFTWARE_INT128`, `COMPILER_RT_BUILD_STANDALONE_LIBATOMIC`, and `COMPILER_RT_BUILD_CRT`. `set_special_properties` records source supersede/provide metadata.

## Control Flow
Standalone builds initialize compiler-rt CMake modules and target triples. The file assembles generic and arch-specific source lists, conditionally adds atomics, unwind, clear-cache, BF16, float16, ARM VFP, AArch64 SME/FMVs, and outline atomics. Apple builds delegate to Darwin helpers and exclude lists; non-Apple builds iterate supported architectures, filter superseded builtins, compile `clang_rt.builtins`, write `.sources.txt` manifests, optionally build standalone `clang_rt.atomic`, and optionally build `clang_rt.crtbegin`/`clang_rt.crtend`.

## Dependencies
It depends on compiler-rt CMake modules such as `builtin-config-ix`, `AddCompilerRT`, `CompilerRTUtils`, `CMakePushCheckState`, and platform helpers. It also depends on architecture source subdirectories and third-party siphash headers.

## Integration Points
The generated builtins runtime is a foundational dependency for compiler-rt and sanitizer runtimes. Darwin integration uses `Darwin-excludes` and `macho_embedded`; test integration uses emitted `.sources.txt` files.

## Risks
Architecture-specific source filtering is complex and easy to regress. Feature probes for BF16, VFP, int128, CET, GPU flags, and AIX libatomic must run with target flags or the wrong sources may be selected. Darwin behavior is delegated, so exclude-list drift changes exported builtins.

## Test/Build Signals
Strong signals are successful `builtins` target generation for every `BUILTIN_SUPPORTED_ARCH`, valid `clang_rt.builtins` archives, correct `.sources.txt` manifests, optional `clang_rt.atomic`, and CRT object generation when enabled.
