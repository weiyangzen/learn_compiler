# Research: sources/llvm-project/lldb/source/DataFormatters/TypeSynthetic.cpp

## Purpose
`TypeSynthetic.cpp` implements synthetic child providers used by LLDB formatters. It supports simple expression-path filters, C++ synthetic front ends, script-backed synthetic providers, and formatter bytecode-backed providers.

## Important APIs/Data Structures
- `TypeFilterImpl` stores child expression paths and exposes a `FrontEnd` for name-to-index lookup.
- `SyntheticChildren` is the common base carrying cascade/skip flags.
- `CXXSyntheticChildren` wraps a native front-end creation callback and description.
- `SyntheticChildrenFrontEnd` provides helpers to create generated children from expressions, addresses, or data and marks them synthetic-generated.
- `ScriptedSyntheticChildren::FrontEnd` bridges to `ScriptInterpreter` wrapper objects.
- `BytecodeSyntheticChildren::FrontEnd` keeps initialization/self data stacks and runs optional bytecode hooks: init, update, num-children, child-at-index, and child-index.

## Control Flow
Filter paths are normalized by adding a leading dot unless the path already starts as a member, pointer, or index expression. Scripted front ends are constructed from the target debugger's script interpreter and delegate all child operations to the interpreter wrapper. Bytecode front ends run init bytecode during construction, update bytecode on refresh, then run individual hook bytecode with the current data stack. Child creation helpers route through `ValueObject` factory methods and set synthetic-generation metadata.

## Dependencies
The file depends on `TypeSynthetic.h`, `ValueObject`, `Debugger`, `Target`, `ScriptInterpreter`, `FormatterBytecode`, `CompilerType`, `StreamString`, LLDB logging, and LLVM `Error` utilities.

## Integration Points
Synthetic providers are stored in `TypeCategoryImpl` filter and synthetic containers. `ValueObject::GetSyntheticValue` and `ValueObjectPrinter` consume front ends when generating children. Scripted providers integrate with Python or other script interpreters through debugger-owned `ScriptInterpreter`. Bytecode providers integrate with `FormatterBytecode`.

## Risks
Expression-path normalization assumes non-empty strings; callers passing empty paths would index `path[0]`. Scripted front ends can become invalid when the backend value has no target, invalid ID, or no interpreter. Bytecode hooks depend on precise stack contracts and report many failures only through logging. The bytecode child-index method has a sensitive guard path around `m_impl.get_child_index`; incorrect null checks would break name lookup.

## Test/Build Signals
Useful tests include filter path normalization, child lookup by name, scripted provider validity and update/reuse behavior, bytecode hook error handling, generated-child metadata, and selection precedence against filters in `TypeCategoryImpl`. Build signals cover changes in `ScriptInterpreter`, `FormatterBytecode`, and `ValueObject` child factory APIs.
