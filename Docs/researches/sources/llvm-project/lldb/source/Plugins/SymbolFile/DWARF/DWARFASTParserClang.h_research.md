# Research: sources/llvm-project/lldb/source/Plugins/SymbolFile/DWARF/DWARFASTParserClang.h

## Purpose
Declares `DWARFASTParserClang`, LLDB's concrete DWARF AST parser for `TypeSystemClang`. The class bridges DWARF DIEs to Clang AST declarations, declaration contexts, compiler types, LLDB `Type` objects, and functions. The header defines the parser's public `DWARFASTParser` interface, protected helpers for type parsing and declaration-context construction, and private helpers for member/layout completion.

## Important APIs/data structures
The class derives from `lldb_private::plugin::dwarf::DWARFASTParser` and exposes `ParseTypeFromDWARF`, `ConstructDemangledNameFromDWARF`, `ParseFunctionFromDWARF`, `CompleteTypeFromDWARF`, declaration lookup/context methods, `ExtractIntFromFormValue`, `GetDIEClassTemplateParams`, `MapDeclDIEToDefDIE`, and `GetObjectParameter`.

Important members include `m_ast`, `m_die_to_decl`, `m_die_to_decl_ctx`, `m_decl_ctx_to_die`, `m_die_to_module`, and `m_clang_ast_importer_up`. Internal structures include `FieldInfo` for bitfield/member layout state, `MemberAttributes` for parsed member attributes, `DelayedAddObjCClassProperty` for deferred Objective-C properties, and `ParsedDWARFTypeAttributes` for general type attributes.

## Control flow
The header organizes the parser into phases: public entry points receive requests from `SymbolFileDWARF`; protected helpers resolve namespaces, blocks, templates, unique type names, Clang modules, and declaration contexts; type-specific parsers create record, enum, modifier, subroutine, array, and pointer-to-member types; private completion helpers parse members, base classes, Objective-C properties, static variables, Rust variants, and bitfield padding.

## Dependencies
It includes local DWARF parser/DIE/form/log headers, LLDB plugin interfaces, Clang AST type declarations, `TypeSystemClang`, `ClangASTImporter`, Objective-C language helpers, and LLVM containers. The declarations assume access to LLDB `CompileUnit`, `SymbolContext`, `Function`, `CompilerType`, `CompilerDecl`, `CompilerDeclContext`, `TypeSP`, and Clang declaration classes.

## Integration points
`DWARFASTParserClang` is selected through the base parser kind `Kind::DWARFASTParserClang` and is consumed by `SymbolFileDWARF` for type and declaration materialization. It integrates with Clang external AST storage by mapping DIEs to Clang decl contexts, and with type uniquing by mapping declaration DIEs to definition DIEs and by copying uniqued class method types across DIEs.

## Risks
The API surface is broad and tightly coupled to both DWARF semantics and Clang AST invariants. Caches use raw `DWARFDebugInfoEntry *` and `clang::DeclContext *` keys, so lifetime expectations must match DWARF unit and AST lifetimes. Helpers such as bitfield synthesis, C++ method uniquing, and Objective-C property finalization rely on implementation ordering that callers must not bypass.

## Test/build signals
Header build health depends on Clang, LLVM ADT, LLDB symbol/type, and local DWARF headers being available with compatible declarations. Tests should compile clients that call the `DWARFASTParser` virtual interface and exercise completion, declaration context lookup, Clang module ownership, template parameter parsing, and member layout reconstruction through the implementation.
