# Research: sources/llvm-project/compiler-rt/lib/orc/compiler.h

## Purpose

`compiler.h` abstracts compiler and platform attributes used throughout the ORC runtime. It keeps symbol visibility, import/export, branch prediction, weak imports, and nodiscard annotations consistent across Windows, Darwin, and ELF-like targets.

## Important APIs and Data Structures

The primary macros are `ORC_RT_INTERFACE`, `ORC_RT_HIDDEN`, `ORC_RT_IMPORT`, `ORC_RT_HAS_CPP_ATTRIBUTE`, `ORC_RT_NODISCARD`, `ORC_RT_LIKELY`, `ORC_RT_UNLIKELY`, and `ORC_RT_WEAK_IMPORT`.

## Control Flow

Including files use these macros on exported C entry points, hidden helpers, imported runtime hooks, and error/result classes. The preprocessor selects definitions based on `_WIN32`, `__APPLE__`, compiler builtins, and available C++ attributes.

## Dependencies

The header is self-contained apart from compiler predefined macros such as `__has_builtin`, `__has_cpp_attribute`, `__GNUC__`, and platform defines.

## Integration Points

Nearly every public ORC runtime source includes this directly or through `common.h`. It is part of the ABI boundary because it controls whether runtime symbols are visible to JITed code and external executors.

## Risks

Incorrect visibility attributes can produce unresolved symbols or accidentally hidden runtime functions. Weak-import semantics vary by object format. Attribute probes must remain valid in both C and C++ modes, especially for compilers that define nonstandard feature-test macros.

## Test and Build Signals

Build signals are clean compilation across supported compilers and object formats. Link signals include exported `ORC_RT_INTERFACE` symbols, hidden internal resolver symbols where expected, and weak dispatch hooks that do not force unavailable dependencies.
