# Research: sources/llvm-project/lldb/source/Plugins/TypeSystem/Clang/TypeSystemClang.h

## Purpose
`TypeSystemClang.h` declares LLDB's Clang-backed `TypeSystem` implementation. It is the bridge between LLDB abstractions such as `CompilerType`, `CompilerDecl`, and `CompilerDeclContext` and Clang AST concepts such as `ASTContext`, `QualType`, `Decl`, `DeclContext`, templates, records, Objective-C interfaces, and function declarations. It also declares `ScratchTypeSystemClang`, the target-level scratch AST used by expression evaluation and utility function creation.

## Important APIs and Data Structures
The central API is `TypeSystemClang`, which derives from `TypeSystem` and overrides type creation, type inquiry, type completion, declaration lookup, child/member access, dumping, parser access, and language support methods. `OptionalClangModuleID` wraps a nonzero Clang module identifier. `TypePayloadClang` encodes typedef/ptrauth payload bits, including an owning module ID and the `ObjCClassBit`.

`TemplateParameterInfos` stores parallel template argument names and `clang::TemplateArgument` values, with optional parameter-pack support. `ScratchTypeSystemClang` extends `TypeSystemClang` with target association, persistent expression variables, an external AST source, and isolated ASTs such as `CppModules`.

## Control flow
This header is declarative, but the intended flow is visible from the APIs. Instances are created through constructors or `CreateInstance`, initialized/terminated as a plugin, and attached to a Clang `ASTContext`. Callers convert Clang `QualType` or declarations into LLDB wrappers with `GetType`, `GetCompilerDecl`, and `CreateDeclContext`, then use override methods to query or modify type structure.

Type completion flows through `GetCompleteDecl`, `GetCompleteType`, `RequireCompleteType`, and Clang external source callbacks such as `CompleteTagDecl` and `CompleteObjCInterfaceDecl`. Scratch AST lookup flows through `ScratchTypeSystemClang::GetForTarget`, which may choose an isolated AST based on `LangOptions`.

## Dependencies
The file depends heavily on Clang AST headers, target information, template metadata, and diagnostics infrastructure. It also depends on LLDB expression, symbol, target, utility, language, and parser abstractions, including `ClangASTMetadata`, `ClangPersistentVariables`, `CompilerType`, `TypeSystem`, `Target`, `ConstString`, and `Flags`.

## Integration points
`TypeSystemClang` integrates with DWARF, PDB, and Native PDB AST parsers through parser accessors and forward-declared parser classes. It is used by expression parsing, symbol file type materialization, formatters, value object child access, Objective-C and C++ type modeling, and target scratch AST management.

## Risks
The class owns or adopts a Clang `ASTContext`, so lifetime and AST ownership must remain consistent with `m_ast_owned`. Many methods accept opaque Clang type pointers; passing a type from the wrong AST risks assertions or subtle corruption. Payload encoding reserves bit 31 for Objective-C completeness, so owning module IDs must fit the remaining bits. Template pack validity depends on parallel vector sizes and pack state invariants.

## Test/Build Signals
Build coverage comes from the Clang type-system plugin and all LLDB code that includes this header. Useful test signals include expression evaluation, type completion from DWARF/PDB, Objective-C class completion, formatter type-name selection, template argument inspection, pointer authentication type handling, and debug builds that exercise `Verify` and AST ownership assertions.
