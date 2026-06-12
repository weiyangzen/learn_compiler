# Research: sources/llvm-project/flang/lib/Parser/program-parsers.cpp

## Purpose

`program-parsers.cpp` defines parser specializations for top-level Fortran program units and procedure/module/interface-related grammar productions. It connects low-level token parsers and expression/type parsers to parse-tree node construction for `Program`, `ProgramUnit`, specification parts, modules, submodules, block data, interfaces, procedures, calls, and related statements.

## Important APIs and Data Structures

- `TYPE_PARSER` and `TYPE_CONTEXT_PARSER` instantiate `Parser<T>::Parse()` specializations for parse-tree node types.
- Top-level productions include `program`, `programUnit`, `normalProgramUnit`, global compiler directives, and `Program`.
- Specification parsing includes `DeclarationConstruct`, `SpecificationPart`, limited specification variants, and `SpecificationConstruct`.
- Program-unit parsers cover `MainProgram`, `Module`, `Submodule`, `BlockData`, function/subroutine subprograms, module subprogram parts, and separate module subprograms.
- Interface/procedure parsers cover `InterfaceBlock`, `InterfaceSpecification`, `ProcedureStmt`, `GenericSpec`, `ProcedureDeclarationStmt`, `FunctionReference`, `CallStmt`, actual arguments, prefixes, suffixes, and end statements.

## Control Flow

Parsing starts at `Parser<Program>`, which skips leading trivia, allows an empty source extension, and parses one or more program units. `programUnit` orders alternatives carefully so modules are recognized before subroutines/functions where keyword prefixes create ambiguity. Statement-level wrappers from `stmt-parser.h` add labels and end-of-statement handling around individual productions.

Specification parts parse OpenACC/OpenMP declarative constructs, compiler directives, `USE`, `IMPORT`, implicit parts, and declaration constructs. Several recovery parsers detect misplaced declarations or executable statements and synthesize `ErrorRecovery` nodes. Subprogram parsers assemble statement, specification, execution, internal subprogram, and end-statement components.

## Dependencies

The file depends on `basic-parsers.h`, expression/misc/token/type parser headers, `stmt-parser.h`, parser character utilities, and `parse-tree.h`. It relies on parser combinators such as `construct`, `first`, `many`, `maybe`, `recovery`, `lookAhead`, `extension`, `indirect`, and `statement`.

## Integration Points

This file is a major integration point between the cooked token stream and Flang's parse tree. It uses declarations from `type-parsers.h`, statement wrappers from `stmt-parser.h`, token primitives from `token-parsers.h`, and parse-tree structures consumed later by semantic analysis. It also admits OpenMP/OpenACC/CUDA and compiler directive constructs into program-unit and specification contexts.

## Risks

Alternative ordering is semantically important; changing it can reinterpret ambiguous text such as `MODULE SUBROUTINE` or function statements without dummy lists. Recovery productions can improve diagnostics but may also consume too much input if placed incorrectly. Language extensions and context-limited specification parts must stay aligned with semantic constraints and standard grammar evolution.

## Test and Build Signals

Signals include parser compilation, parse tests for every program-unit kind, interfaces, module procedures, nested internal subprograms, statement functions, calls with CUDA chevrons, generic specs, malformed declarations, and recovery near `END`/`CONTAINS`. Ambiguity regression tests around module prefixes and omitted function dummy lists are especially relevant.
