# Research: sources/llvm-project/lldb/unittests/Expression/CppModuleConfigurationTest.cpp

## Purpose
This file tests `CppModuleConfiguration`, which infers whether LLDB can import the C++ standard-library module and which include directories should be supplied for expression parsing.

## Important APIs/Data Structures
The fixture uses an in-memory LLVM VFS, initializes LLDB `FileSystem` with it, and provides `makeFiles` to populate a `FileSpecList` while adding every path to the VFS. `ResourceInc()` appends `include` to `GetClangResourceDir()`. The API under test is `CppModuleConfiguration(files, llvm::Triple)`, queried through `GetImportedModules()` and `GetIncludeDirs()`.

## Control Flow
Each test constructs synthetic filesystem paths for C library headers, libc++ headers, module maps, sysroots, target-specific include directories, Xcode layouts, v2 libc++, unrelated libraries, missing prerequisites, libstdc++, and ambiguous C/libc++ candidates. It then checks whether module `std` is imported and whether include directories are ordered as expected.

## Dependencies
The file depends on LLDB's Clang expression parser module configuration, Clang host helpers, FileSystem and HostInfo initialization, LLVM VFS, LLVM triples/path utilities through included headers, GoogleTest, and GoogleMock matchers.

## Integration Points
The inferred configuration feeds expression parser setup for C++ module imports. It connects target triple detection, virtual filesystem discovery, Clang resource includes, C library headers, and libc++ module maps.

## Risks
The tests intentionally reject ambiguous or incomplete configurations; real systems with multiple SDKs or nonstandard include layouts can be sensitive to this logic. Several path strings look synthetic and closely tied to POSIX style; Windows-specific behavior is not represented here.

## Test/Build Signals
Passing tests indicate LLDB imports `std` only when it finds a coherent C library plus libc++ module-map setup and produces deterministic include directory ordering for common Linux, sysroot, local build, Xcode, target-specific, and rejection cases.
