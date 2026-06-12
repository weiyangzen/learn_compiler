# Research: sources/llvm-project/flang/lib/Parser/Fortran-parsers.cpp

## Purpose
This file is a major top-level grammar partition for Flang's Fortran parser. It defines parsers for names, intrinsic and defined operators, constants, type specifications, derived type definitions, declarations, designators, allocation/deallocation, compiler directives, and several legacy or extension constructs.

## Important APIs/data structures
- Core lexical/grammar parsers include `name`, `definedOperator`, `literalConstant`, `namedConstant`, `typeParamValue`, `typeSpec`, `declarationTypeSpec`, and `intrinsicTypeSpec`.
- Type and declaration parsers cover integer/real/complex/character/logical/unsigned/vector specs, kind and length selectors, derived types, components, type-bound procedures, enums, entity declarations, attributes, array specs, coarray specs, implicit/import/namelist/equivalence/common statements, and language binding.
- Designator and variable parsers include `designator`, `variable`, `substring`, `dataRef`, `partRef`, `structureComponent`, `imageSelector`, and allocation-related object parsers.
- Directive and extension parsers include compiler directives, CUDA attributes, Cray pointers, DEC structures/unions/maps, arithmetic IF, ASSIGN, assigned GOTO, and PAUSE.

## Control flow
Most grammar is expressed through `TYPE_PARSER` and `TYPE_CONTEXT_PARSER` macros over parser combinators. The file carefully orders ambiguous alternatives: intrinsic operators before defined operators, intrinsic type specs before derived type specs with lookahead, character literal substring before literal constant, function reference before designator in variable parsing, and structure constructor repairs after derived-type-spec ambiguity. Complex declarations parse a leading type spec, optional attribute lists before `::`, and entity/component lists. Recursive constructs such as derived type definitions, structures, unions, maps, and type-bound procedure parts parse opening statements, repeated body elements, and required end statements with recovery.

## Dependencies
- Uses `basic-parsers.h`, `expr-parsers.h`, `misc-parsers.h`, `stmt-parser.h`, `token-parsers.h`, and `type-parser-implementation.h`.
- Depends on parse-tree declarations in `flang/Parser/parse-tree.h` and feature/user-state support in `flang/Parser/user-state.h`.
- Calls expression parsers for kind selectors, constant expressions, initialization, bounds, allocation specs, designators, and statement expressions.

## Integration points
- Provides many parsers consumed by `expr-parsers.cpp`, `executable-parsers.cpp`, `io-parsers.cpp`, and OpenACC/OpenMP grammar partitions.
- `ImplicitPart`, `ImplicitPartStmt`, and internal subprogram parsers connect declaration grammar to program-unit parsing outside this listed subset.
- Designator, variable, allocation, and declaration parsers intentionally defer symbol-dependent distinctions to semantic analysis.
- `extension` and `deprecated` wrappers connect nonstandard syntax acceptance to language feature controls and diagnostics.

## Risks
- Alternative order is critical for ambiguous Fortran syntax, especially type names versus intrinsic type keywords, `TYPE(...)` forms, literals versus substrings, and data refs versus function references.
- Many productions accept broader syntax so semantic analysis can resolve rank, type, symbol, and procedure/data distinctions; parser-only changes can shift diagnostics between phases.
- Error recovery parsers can synthesize `ErrorRecovery` nodes; broadening them may hide real syntax errors.
- Legacy extensions such as DEC structures, Cray pointers, CUDA attributes, and deleted statements must remain feature-gated or deprecated as appropriate.

## Test/build signals
- Parser tests should cover declarations, derived types, type-bound procedures, enum definitions, array/coarray specs, implicit/import statements, designators, allocation, compiler directives, and legacy extensions.
- Negative tests should assert diagnostics for misplaced type parameter definitions, missing end statements, malformed declarations, unknown directives, and named construct recovery.
- Semantic tests are also required because this file deliberately defers symbol-sensitive distinctions and many constraints.
