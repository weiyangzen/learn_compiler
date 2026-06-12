# Research: sources/llvm-project/lldb/unittests/Core/MangledTest.cpp

## Purpose
Tests LLDB mangled-name recognition, demangling, symbol lookup indexing, and tracked demangled name ranges.

## Important APIs/data structures
Uses `Mangled`, `DemangledNameInfo`, `CPlusPlusLanguage`, `Module`, `SymbolContextList`, `TestFile::fromYaml`, LLVM Itanium demangler parser, and custom `TrackingOutputBufferDeleter`/`TestAllocator` helpers.

## Control flow
Early tests check valid and invalid C++, block invocation, Rust v0, D, Swift mangling scheme recognition, and `Mangled` boolean state. A YAML ELF fixture verifies `Module::FindFunctionSymbols` behavior for unmangled names, Itanium symbols, linker annotations, constructors/destructors, excluded Itanium patterns, Objective-C names, and invalid mangled names. Later parameterized tests validate demangled range tracking and reconstruct demangled function names from tracked parts.

## Dependencies
Depends on C++ language, ELF object-file, symtab symbol-file plugins, FileSystem/HostInfo subsystems, LLVM demangle test cases, test-file YAML support, and gtest.

## Integration points
Integrated into `LLDBCoreTests` to protect the symbol lookup and display path that turns mangled symbol names into searchable function identities.

## Risks
Large fixture tables are sensitive to demangler output changes. Plugin initialization is required for module-backed symbol tests. Some tests intentionally skip non-function demangle cases during reconstruction.

## Test/build signals
Runtime signal is gtest pass across direct demangling, module lookup counts, range validity, and reconstruction against LLVM demangle test cases.
