# Research: sources/llvm-project/lld/CMakeLists.txt

## Purpose

This top-level CMake file configures the LLD linker project, both as part of the LLVM monorepo and as a standalone build. It sets project metadata, locates LLVM/lit/test tools, configures version headers, defines options, and adds LLD subdirectories.

## Important APIs and Data Structures

Key CMake variables and targets include `LLD_BUILT_STANDALONE`, `LLVM_COMMON_CMAKE_UTILS`, `LLD_TOOLS_INSTALL_DIR`, `LLD_VENDOR`, `LLD_VERSION`, `LLD_BUILD_TOOLS`, `LLD_DEFAULT_LD_LLD_IS_MINGW`, `LLVM_EXTERNAL_LIT`, `LLDUnitTests`, and `lld-headers`. It includes modules such as `AddLLVM`, `TableGen`, `HandleLLVMOptions`, `GetErrcMessages`, `CheckAtomic`, and `AddLLD`.

## Control Flow

CMake detects standalone mode, initializes C++ standard and LLVM package paths, locates test tooling when tests are enabled, configures lit defaults, computes the LLD version from LLVM package version, prevents in-source builds, sets module/include paths, processes feature options, and adds subdirectories for Common, tools, tests, docs, COFF, ELF, MachO, MinGW, and wasm.

## Dependencies

It depends on CMake 3.20, LLVM CMake modules, LLVM build or install tree variables, Python/lit/FileCheck/not for tests, optional VTune libraries, and target configuration from the surrounding LLVM build.

## Integration Points

This file is the entry point for building every LLD backend. It configures generated `Version.inc`, LLD include paths, installation of public headers, test targets, and the COFF backend directory researched in this group.

## Risks

Standalone and monorepo modes must remain aligned. Incorrect module paths or LLVM tool discovery can silently disable tests. Version parsing affects displayed linker versions. In-source build protection prevents source tree corruption.

## Test and Build Signals

Signals include successful CMake configuration, generated `include/lld/Common/Version.inc`, available `check-lld`/test targets when enabled, built backend libraries, and correct installation of `lld` headers/tools.
