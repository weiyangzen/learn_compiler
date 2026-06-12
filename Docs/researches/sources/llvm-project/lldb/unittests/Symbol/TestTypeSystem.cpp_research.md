# Research: sources/llvm-project/lldb/unittests/Symbol/TestTypeSystem.cpp

## Purpose
This file tests failure behavior of `TypeSystemMap::GetTypeSystemForLanguage` when no usable module or target-backed type-system provider exists. It ensures error reporting is stable for unsupported languages and missing contexts.

## Important APIs/Data Structures
Key APIs are `TypeSystemMap::GetTypeSystemForLanguage` overloads for `Module *` and `Target *`, `Module`, `ModuleSpec`, and LLVM expected-error matchers. The test fixture initializes `FileSystem` and `HostInfo` with `SubsystemRAII`.

## Control Flow
Three tests call `GetTypeSystemForLanguage` with an invalid module, a null module, and a null target. Each case checks both `eLanguageTypeUnknown` and `eLanguageTypeC`, with `can_create` set to both true and false, and expects a failure message stating that the relevant language type system does not exist.

## Dependencies
The file depends on LLDB core module support, host/file-system initialization, `lldb/Symbol/TypeSystem.h`, and gtest. It deliberately avoids loading the Clang type-system plugin, which is why C language lookups fail.

## Integration Points
`TypeSystemMap` is used by modules, targets, and symbol files to obtain language-specific type systems. These tests define the negative contract for callers that ask for a type system without an initialized provider or valid owning context.

## Risks
Error-message strings are asserted exactly through matcher text, so wording changes in `TypeSystemMap` can break tests even if behavior remains correct. Loading additional type-system plugins in the fixture would alter the expected failure path.

## Test/Build Signals
Passing tests confirm that missing module/target contexts fail cleanly, `can_create` does not create unsupported systems, and diagnostics for unknown and C language requests remain stable.
