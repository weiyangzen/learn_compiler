# Research: sources/llvm-project/flang/include/flang/Parser/parse-tree.h

## Purpose

This header defines Flang parser AST node types for successful reductions of Fortran grammar productions, plus supported extensions such as CUDA Fortran, compiler directives, OpenMP, and OpenACC. The design closely mirrors numbered standard grammar rules, so most node names, comments, and field layouts map directly to Fortran syntax productions.

## Important APIs/data structures

- Node construction is standardized by `BOILERPLATE`, `WRAPPER_CLASS`, `UNION_CLASS_BOILERPLATE`, and `TUPLE_CLASS_BOILERPLATE`. These macros make most nodes move-only, non-default-constructible, and marked with traits used by visitors and helper templates.
- `Program` is the top-level wrapper around `std::list<ProgramUnit>`. `ProgramUnit` variants cover main programs, functions, subroutines, modules, submodules, block data, compiler directives, and OpenACC routine constructs.
- `Statement<T>` and `UnlabeledStatement<T>` provide uniform source provenance and optional labels for statement productions.
- `Name` stores a `CharBlock` and a mutable `semantics::Symbol *` filled during semantic analysis. Many declarations and references are aliases or wrappers around `Name`.
- Expression and reference nodes include `Expr`, `Designator`, `Variable`, `DataRef`, `PartRef`, `ArrayElement`, `StructureComponent`, `FunctionReference`, and `CallStmt`. Several carry mutable `TypedExpr`, `TypedCall`, or `TypedAssignment` caches populated after semantic analysis.
- Constraint wrappers such as `Scalar<T>`, `Constant<T>`, `Integer<T>`, `Logical<T>`, and `DefaultChar<T>` encode grammar constraints without immediately enforcing semantic validity.
- Directive subtrees model compiler directives, OpenMP clauses and constructs, OpenACC clauses and constructs, and CUDA Fortran constructs such as `CUDAAttributesStmt`, CUDA call chevrons, and `CUFKernelDoConstruct`.

## Control flow

The file is declarative, but it defines the tree shape consumed by parser reductions. A parse starts at `Program`, descends through `ProgramUnit`, then separates specification, execution, and internal subprogram parts. Statement-level alternatives use `std::variant` unions to capture grammar choices, while recursive productions use `common::Indirection` to maintain ownership and avoid infinite type size. Later compiler phases traverse these nodes, resolve ambiguous syntactic forms, and fill semantic caches on mutable fields.

## Dependencies

The header depends on parser primitives such as `char-block.h`, `characters.h`, `format-specification.h`, `message.h`, and `provenance.h`. It also uses `flang/Common` helpers for enums, indirection, references, and idioms, plus `flang/Support/Fortran.h`. OpenMP and OpenACC nodes depend on generated LLVM frontend headers and enum definitions. Semantic and evaluate entities are forward-declared to avoid direct semantic headers while allowing analysis caches.

## Integration points

- Parser combinators construct these node types as grammar productions reduce.
- `tools.h`, visitors, unparsing, semantic analysis, lowering, and diagnostics depend on the traits and conventional member names `u`, `t`, `v`, and `source`.
- Semantic analysis binds `Name::symbol`, `TypeSpec::declTypeSpec`, `DerivedTypeSpec::derivedTypeSpec`, typed expression caches, assignment caches, and OpenMP atomic analysis fields.
- CUDA, OpenMP, and OpenACC parser support integrates through dedicated AST variants that can appear in specification or execution parts.

## Risks

- The macro-based class pattern is compact but makes API drift hard to audit; changes to a convention can affect many visitors.
- Many grammar ambiguities are intentionally represented syntactically and resolved later. Consumers must not assume parse-tree shape alone proves semantic validity.
- Mutable semantic caches make nodes phase-dependent; code must distinguish raw parse state from analyzed state.
- Adding a new grammar alternative requires updates outside this header, including parsers, visitors, unparsers, semantic checks, and tests.
- Large variants are sensitive to order and exact type spelling; mechanical changes can cause compile-time breakage in visitors.

## Test/build signals

Useful signals are successful compilation of parser, semantics, unparser, OpenMP/OpenACC, and CUDA-enabled Flang targets, plus tests that parse representative Fortran programs. Focused regression coverage should include unparsing round trips, semantic binding of names and expressions, labeled DO handling, directive constructs, CUDA call launches, and error recovery alternatives.
