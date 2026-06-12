# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/Clang/ClangHighlighter.h

## Purpose
This header declares LLDB's Clang syntax highlighter plugin class.

## Important APIs/data structures
`ClangHighlighter` derives from `Highlighter`, stores an LLVM `StringSet<> keywords`, returns the highlighter name `"clang"`, implements `Highlight`, and exposes `isKeyword`. Static plugin hooks are `CreateInstance`, `Initialize`, `Terminate`, and `GetPluginNameStatic`.

## Control flow
The header contains no substantial execution beyond inline name/plugin accessors. Construction, keyword initialization, syntax coloring, and plugin registration behavior are implemented in the `.cpp`.

## Dependencies
It includes `lldb/Core/Highlighter.h`, `lldb/Utility/Stream.h`, `llvm/ADT/StringSet.h`, and `<optional>`.

## Integration points
The class implements the common LLDB `Highlighter` interface and participates in LLDB's plugin manager through its static methods. Consumers can query `GetName()` and call `Highlight` polymorphically.

## Risks
The keyword set is a private implementation detail, so correctness depends on constructor initialization in the `.cpp`. The class has no explicit destructor, relying on base-class cleanup and value-type members.

## Test/build signals
Build validation is successful inclusion by the Clang highlighter implementation and plugin registration code. Tests should instantiate through `CreateInstance` and exercise `Highlight` through the base `Highlighter` interface.
