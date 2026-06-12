# Research: sources/llvm-project/flang/lib/Semantics/program-tree.cpp

## Purpose

`program-tree.cpp` builds and maintains `ProgramTree` nodes from parser program units. The tree captures the semantic nesting structure of main programs, functions, subroutines, separate module procedures, modules, submodules, and block data units, along with relevant statement pointers, end statements, entry statements, generic specs, binding specs, child subprograms, and eventual semantic scopes.

## Important APIs/Data Structures

- Static collectors `GetEntryStmts` scan specification and execution parts for `ENTRY` statements.
- `GetGenerics` collects generic specs from `GENERIC` statements and generic `INTERFACE` blocks.
- `BuildSubprogramTree` constructs nodes for subprogram-like units and recursively builds internal subprogram children.
- `BuildModuleTree` constructs nodes for module/submodule-like units and recursively builds module subprogram children.
- `ProgramTree::Build` overloads handle each parser program-unit kind.
- Query/update methods include `GetParentId`, `IsModule`, `GetSubpFlag`, `HasModulePrefix`, `GetKind`, `set_scope`, `AddChild`, `AddEntry`, and `AddGeneric`.

## Control Flow

Top-level `ProgramTree::Build(const parser::ProgramUnit &, SemanticsContext &)` visits the parser variant, builds an optional node for the concrete unit, checks it exists, and stores it in `SemanticsContext`. Main programs, functions, subroutines, separate module subprograms, modules, submodules, and block data each extract their start/end statements and names, call the appropriate helper, then attach statement and end-statement pointers.

Subprogram helpers collect entries from specification and execution parts, collect generic specs, and recursively visit internal subprogram parts. Module helpers collect generic specs and recursively visit module subprogram parts. Compiler directives at program-unit position are ignored with an optional warning and return no tree node. `OpenACCRoutineConstruct` is treated as an invalid call target and dies if used.

After construction, semantic resolution can call `set_scope` to attach a `Scope` and add the end statement source range. Query methods inspect the stored statement variant to classify node kind, determine subprogram flags, detect `MODULE` procedure prefixes, and retrieve submodule parent identifiers.

## Dependencies

This file depends on `flang/Semantics/program-tree.h`, parser character blocks and parse-tree statement variants, semantic `Scope` and `SemanticsContext`, and common visitor/idiom helpers. It does not perform name resolution itself; it builds structural metadata from parse-tree shapes.

## Integration Points

- `SemanticsContext::SaveProgramTree` owns the constructed top-level node.
- Name resolution uses the tree to establish scopes, source ranges, parent/child program-unit relationships, entry statements, generic declarations, and module/submodule classification.
- `HasModulePrefix` supports separate module procedure handling by detecting either `MODULE PROCEDURE` statements or `MODULE` prefixes on function/subroutine statements.
- `GetParentId` provides submodule parent metadata needed by module/submodule semantic processing.

## Risks

- Parser tuple and variant layouts are accessed directly with `std::get`; parse-tree structural changes require precise updates here.
- Empty-name main programs and unnamed block data use static `parser::Name` objects. Code using names must tolerate empty source/name fields.
- `ProgramTree::GetKind` assumes `stmt_` is one of the handled statement pointer variants; invalid or unset statement state would hit variant assumptions.
- `set_scope` requires `endStmt_` to be present and adds its source range to the scope; missing end statement state triggers `CHECK`.
- Compiler directives at program-unit position are dropped, so warning policy is the only observable signal.

## Test/Build Signals

Useful tests include programs with internal subprograms, module subprogram parts, separate module procedures, submodules with parent identifiers, functions/subroutines with language binding specs, `ENTRY` in specification and execution parts, generic statements, generic interfaces, unnamed main programs, unnamed block data, and ignored compiler directives. Build failures can signal parser tuple/variant drift. Semantic failures may appear later as missing scopes, incorrect module procedure classification, missing entry records, or generic resolution differences.
