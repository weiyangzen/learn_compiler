# Research: sources/llvm-project/bolt/runtime/CMakeLists.txt

## Purpose

`bolt/runtime/CMakeLists.txt` builds BOLT's freestanding runtime libraries for instrumentation and hugify support. It configures runtime headers, selects architecture-specific compiler flags, installs static archives, and optionally copies them into LLVM's library directory for non-standalone builds.

## Important APIs and Data Structures

- `project(libbolt_rt_project)` defines the runtime subproject.
- `check_include_files(elf.h HAVE_ELF_H)` and `configure_file(config.h.in config.h)` produce the runtime configuration header.
- `add_library(bolt_rt_instr STATIC instr.cpp ...)` builds the instrumentation runtime archive.
- `add_library(bolt_rt_hugify STATIC hugify.cpp ...)` builds the huge-page runtime archive.
- `BOLT_RT_FLAGS` centralizes freestanding flags: no exceptions, no RTTI, no stack protector, PIC, and omitted frame pointers.
- Architecture branches add x86_64, riscv64, and aarch64-specific flags; aarch64 conditionally uses `-mno-outline-atomics`.
- A Darwin/Clang branch builds `bolt_rt_instr_osx` targeting `x86_64-apple-darwin19.6.0`.

## Control Flow

CMake sets C++17 and disables compiler extensions, checks for `elf.h`, configures `config.h`, and defines the two primary static runtime targets. In integrated LLVM builds it adds post-build copy commands that place the archives into `${LLVM_LIBRARY_DIR}`. It then composes freestanding compiler flags, augments them by target processor, attaches them to each runtime target, and installs the resulting archives. On Darwin with Clang, it adds a separate OS X instrumentation target with the same source and runtime flags plus an explicit target triple.

## Dependencies

The file depends on CMake modules `CheckCXXCompilerFlag`, `CheckIncludeFiles`, and `GNUInstallDirs`, LLVM variables such as `LLVM_LIBDIR_SUFFIX`, `LLVM_LIBRARY_DIR`, and `BOLT_BUILT_STANDALONE`, and the local sources `instr.cpp`, `hugify.cpp`, and `config.h.in`.

## Integration Points

The produced static archives are linked or embedded by BOLT into rewritten binaries when instrumentation or hugify features are enabled. The configured `config.h` feeds `common.h`, which gates ELF support in the runtime. The build flags are coupled to naked assembly wrappers in the runtime sources, especially the frame-pointer omission requirement.

## Risks

The runtime assumes a freestanding environment; accidental standard-library calls can break linking into arbitrary programs. Compiler defaults from distributions can conflict with naked functions, which is why `-fomit-frame-pointer` is forced. Architecture flag drift can cause illegal instructions or register use in runtime code. The non-standalone copy step must match archive output directories or downstream BOLT tools may miss runtime archives.

## Test and Build Signals

Build signals include successful static archive creation for `bolt_rt_instr` and `bolt_rt_hugify`, successful generation of `config.h`, and successful install/copy steps. Cross-architecture signals include x86_64 builds with general-register-only flags, aarch64 builds with accepted atomics flags when available, and Darwin builds of `bolt_rt_instr_osx`. Runtime tests should verify that BOLT can embed the archives into instrumented or hugified binaries.
