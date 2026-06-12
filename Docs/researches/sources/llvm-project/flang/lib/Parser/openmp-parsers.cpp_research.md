# Research: sources/llvm-project/flang/lib/Parser/openmp-parsers.cpp

## Purpose

`openmp-parsers.cpp` is the top-level grammar implementation for parsing OpenMP directives, clauses, directive specifications, and OpenMP executable/declarative constructs in Flang. It maps cooked source beginning with the OpenMP sentinel to parse-tree nodes such as `OmpDirectiveSpecification`, `OmpClause`, `OpenMPConstruct`, `OpenMPLoopConstruct`, and `OpenMPDeclarativeConstruct`.

## Important APIs and Data Structures

- `OmpDirectiveNameParser` builds a directive-name parser from LLVM OpenMP directive spellings across supported OpenMP versions, sorted by descending spelling length so compound directives are matched before prefixes.
- `OmpDirectiveSpecificationParser` parses directive name, optional argument list, optional clause list, and special cases such as deprecated `FLUSH` syntax and `DECLARE VARIANT` argument ambiguity.
- `OmpClauseListParser`, `Parser<OmpClause>`, and many `TYPE_PARSER` definitions encode clause syntax, clause modifiers, context selectors, object lists, reduction specifiers, mapper specifiers, stylized expressions, and directive-specific arguments.
- Construct parsers include `OmpBeginDirectiveParser`, `OmpEndDirectiveParser`, `OmpStatementConstructParser`, `OmpBlockConstructParser`, `OmpLoopConstructParser`, `OmpAtomicConstructParser`, and specialized parsers for sections, standalone, declarative, allocation, dispatch, critical, assume, and metadirective constructs.
- Helper combinators include `asBlock`, `cons`, `unwrap`, `operator>=` for lookahead-gated parsing, and `predicated` for semantic filtering of parser results.

## Control Flow

Parsing starts at `startOmpLine`, which consumes leading statement space and the `!$OMP` sentinel. Declarative constructs then dispatch through `OpenMPDeclarativeConstruct`, while executable constructs dispatch through `OpenMPConstruct` after verifying that the directive can appear in the execution part.

Directive specification parsing first tries deprecated `FLUSH` old syntax, then a `DECLARE VARIANT`-specific argument parser, then standard `directive [(arguments)] [clauses]` form. Clause parsing is mostly a long alternatives parser keyed by clause keyword, with each clause delegating to its own typed parser for arguments and modifiers.

Block and loop constructs parse a begin directive, parse a structured body, and optionally parse an end directive. Loop parsing uses LLVM directive association metadata to distinguish loop nests from loop sequences. Atomic parsing speculatively parses a small bounded tail looking for an end directive, then falls back to a single-statement form, guarded by a static recursion flag.

Stylized OpenMP expressions are first parsed only to capture source and parser state. After a containing directive specification completes, `OmpStylizedInstanceCreator` instantiates expressions for the OpenMP special variables and type names needed by `DECLARE REDUCTION`.

## Dependencies

This file depends on local parser combinator headers (`basic-parsers.h`, `expr-parsers.h`, `misc-parsers.h`, `stmt-parser.h`, `token-parsers.h`, `type-parser-implementation.h`), parse-tree definitions, OpenMP utility helpers, parser tools, and LLVM OpenMP metadata from `llvm/Frontend/OpenMP/OMP.h`. It also uses LLVM containers and algorithms such as `llvm::Bitset`, `llvm::StringSet`, `llvm::ArrayRef`, and `llvm::stable_sort`.

## Integration Points

The file is the OpenMP grammar endpoint consumed by the broader Fortran parser through `OpenMPConstruct`, `OpenMPDeclarativeConstruct`, `OpenMPExecDirective`, `OpenMPMisplacedEndDirective`, and `OpenMPInvalidDirective` parsers. It creates parse-tree nodes later interpreted by semantic analysis, name resolution, OpenMP validation, and unparsing. It relies on `parse-tree.cpp` methods for directive identity, clause identity, atomic classification, and stylized-expression variable names, and on `openmp-utils.cpp` for helpers such as `FindClause`, `GetFortranBlockConstruct`, and OpenMP loop/allocate utilities.

## Risks

Directive and clause ordering is correctness-sensitive: compound directive names must be tried before prefixes, `CANCELLATION POINT` before `CANCEL`, `OmpDoacross` before task dependence, and `OmpBlockConstruct` before standalone `ORDERED`. The parser deliberately accepts some incomplete or semantically invalid forms so later semantic checks can issue better diagnostics; moving validation here could change diagnostics or reject recoverable inputs. The static atomic recursion guard is noted as needing `thread_local` if parsing becomes parallel. The `OmpClause` alternatives are manually maintained and can drift from LLVM OpenMP metadata or parse-tree variants.

## Test and Build Signals

Build signals include successful compilation against current `OMP.inc` directive and clause enums and all referenced parse-tree node types. Parser test signals include OpenMP directive spelling coverage across versions, old and new `FLUSH` syntax, `DECLARE VARIANT` versus `DECLARE REDUCTION` ambiguity, clause modifier parsing with and without commas, structured block and loop association handling, atomic constructs with optional end directives, sections/section grouping, misplaced `END` diagnostics, and invalid directive recovery.
