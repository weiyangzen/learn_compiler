# Research: sources/llvm-project/flang/lib/Parser/type-parsers.h

## Purpose

`type-parsers.h` declares the `Parser<T>` template and named parser objects for the Fortran grammar's parse-tree types. It provides declarations that let grammar productions refer to each other before their concrete `Parse()` specializations are defined.

## Important APIs and Data Structures

- `template <typename A> struct Parser` defines the common parser interface with `resultType = A` and static `Parse(ParseState&)`.
- `CONTEXT_PARSER(contextText, pexpr)` wraps parser expressions with instrumentation and diagnostic context.
- Placeholder `TYPE_PARSER` and `TYPE_CONTEXT_PARSER` macros allow grammar files to be included or referenced without generating implementations until `type-parser-implementation.h` overrides them.
- Named constexpr parser instances cover top-level programs, specification/execution parts, names, literals, type specs, declarations, expressions, I/O, interfaces, procedures, compiler directives, OpenACC/OpenMP constructs, and extension types.

## Control Flow

Parser implementation files use named `Parser<T>` objects to compose grammar productions recursively. The declarations here avoid ordering problems: a production can refer to `expr`, `typeSpec`, `functionSubprogram`, or directive parsers even when their definitions live in another file. Concrete parsing behavior is supplied later by macro-generated specializations.

## Dependencies

The header depends on instrumented parser infrastructure, parse-tree type definitions, and optional support. It is included by token and grammar parser files that need shared parser declarations.

## Integration Points

This is the central registry of parser entry points for Flang's grammar. Files such as `program-parsers.cpp`, expression parsers, executable parsers, I/O parsers, OpenMP/OpenACC parsers, and type/declaration parsers coordinate through these declarations.

## Risks

Adding or renaming parse-tree types requires keeping this registry, implementation specializations, and grammar references consistent. Because all named parser objects are constexpr globals, missing specializations often surface as link or compile failures. Parser declaration order can also hide circular grammar dependencies that require `indirect()`.

## Test and Build Signals

Signals include successful compilation and linking of all parser implementation files, no missing `Parser<T>::Parse()` definitions, parser instrumentation contexts working where expected, and grammar tests covering newly added parser entry points.
