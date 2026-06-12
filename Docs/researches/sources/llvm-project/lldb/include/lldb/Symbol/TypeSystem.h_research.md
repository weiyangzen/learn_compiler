# Research: sources/llvm-project/lldb/include/lldb/Symbol/TypeSystem.h

## Purpose
`TypeSystem.h` declares LLDB's language-plugin interface for AST/type semantics. It hides concrete compiler AST nodes behind opaque pointers and provides all operations needed by `CompilerType`, `CompilerDecl`, expression evaluation, value display, type completion, and formatter logic.

## Important APIs and Data Structures
`lldb_private::TypeSystem` inherits `PluginInterface` and `enable_shared_from_this`. It exposes factory methods for module or target language instances, lifecycle `Finalize`, parser accessors for DWARF/PDB/native PDB, declaration and declaration-context methods, debug verification, extensive type classification, type completion, pointer/authentication metadata, naming, type info/class/language, related-type construction, bit-size/encoding/format/children/fields/base classes/template arguments, dumping, expression/function-caller/utility-function hooks, formatter support, dynamic-resolution hints, statistics, and a `SymbolFile *` back-pointer.

`TypeSystemMap` owns a language-keyed map of `TypeSystemSP`, protects it with a mutex, finalizes on clear, iterates systems, and creates or retrieves systems for modules or targets.

## Control Flow
Modules or targets request a type system for a language through `TypeSystemMap`. The map reuses an existing system supporting the language or calls a creation callback. Symbol files bind themselves to a type system through `SetSymbolFile` exactly once, allowing lazy type completion to route back to debug info. Most user-facing type operations enter through wrapper classes and dispatch to the owning `TypeSystem` with the opaque compiler type pointer.

## Dependencies
The header depends on LLVM APFloat/APSInt, dense maps, JSON/errors/casting, plugin infrastructure, expression APIs, compiler declaration/context wrappers, `Type`, `Scalar`, LLDB forward/private/types declarations, atomics, mutexes, optional values, and strings.

## Integration Points
This is the main contract between LLDB's language-independent core and language plugins such as Clang, Swift, PDB, DWARF AST parsers, expression evaluators, formatter lookup, dynamic type resolution, and debug-info statistics.

## Risks
Opaque compiler type pointers must never be used with a different `TypeSystem`; the interface relies on caller discipline and debug `Verify` support. `SetSymbolFile` uses an atomic compare-exchange and asserts on rebinding, so module/symbol-file ownership assumptions must hold. The interface is very large; default methods may silently return unsupported values. `TypeSystemMap::Clear` must coordinate with concurrent access and finalization. Child/field offset APIs mix bits, bytes, signed offsets, and language flags, which are easy to mishandle.

## Test/Build Signals
Tests should cover per-language creation/reuse, finalization, symbol-file binding, opaque type verification, classification and completion for representative language types, child/field/base/template introspection, expression creation hooks, formatter hooks, statistics reporting, and concurrent `TypeSystemMap` access. Build signals include every language plugin implementing the pure virtual surface.
