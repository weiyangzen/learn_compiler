# Research: sources/llvm-project/flang/lib/Parser/unparse.cpp

## Purpose
`unparse.cpp` converts Flang parse-tree nodes back into Fortran source text. It implements a large `UnparseVisitor` over parser node types and uses the generic parse-tree walking framework to emit keywords, punctuation, labels, indentation, continuation lines, directives, and optional analyzed expression text.

## Important APIs/data structures
The central type is `Fortran::parser::UnparseVisitor`, constructed with an `llvm::raw_ostream`, language options, source encoding, keyword capitalization preference, backslash escape preference, an optional `preStatementType` callback, and an optional `AnalyzedObjectsAsFortran` printer. Public-facing instantiations at the end provide `Unparse<Program>`, `Unparse<Expr>`, and `Unparse<OpenMPDeclarativeConstruct>`.

The visitor uses overloaded `Unparse`, `Before`, and `Post` callbacks for parse-tree node types. Helper emitters include `Put`, `PutNormalized`, `PutKeywordLetter`, `Word`, `Walk`, and `WalkTupleElements`. State fields such as `indent_`, `column_`, `maxColumns_`, `openaccDirective_`, `openmpDirective_`, `structureComponents_`, and `capitalizeKeywords_` govern formatting.

## Control flow
Generic `Pre` dispatch detects whether a node has a local `Unparse` overload. If so, it calls `Before`, `Unparse`, and `Post`, then prevents default child traversal. Otherwise it may print a semantics-provided typed expression via `AnalyzedObjectsAsFortran`, or it allows the parse-tree walker to recurse.

Statement nodes run a `preStatement_` callback when provided, emit labels, then end with a newline in `Post`. Most of the file is ordered roughly by Fortran grammar rules and maps each parse-tree node to emitted tokens and recursive `Walk` calls. Near the end, `Put` handles indentation, column tracking, fixed continuation at column limits, and special OpenMP/OpenACC continuation prefixes. The template `Unparse` function creates the visitor and invokes `Walk`.

## Dependencies
This file depends heavily on parser node definitions and traversal support: `flang/Parser/parse-tree.h`, `parse-tree-visitor.h`, `tools.h`, `characters.h`, and `unparse.h`. It also uses common utilities such as `common::visit`, `common::Indirection`, string encoding helpers, `Fortran::Support` language options, and `llvm::raw_ostream`.

## Integration points
The exported `Unparse` template is the parser library's source regeneration entry point. Semantic rewriting can affect output through `AnalyzedObjectsAsFortran`, which prints typed expressions when available. OpenMP and OpenACC parse-tree nodes are printed here, so semantic canonicalization of directive constructs directly changes the structure this visitor emits.

## Risks
The visitor is broad and grammar-coupled: changes to parse-tree node tuple layouts or new grammar alternatives need matching formatting logic. Column continuation logic is stateful and differs for OpenMP/OpenACC directives, so misplaced `BeginOpenMP`, `EndOpenMP`, `BeginOpenACC`, or `EndOpenACC` calls can corrupt directive output. The semantics-expression shortcut can bypass child unparsing, so consumers must ensure typed expressions preserve the intended spelling where exact source reproduction matters.

## Test/build signals
Build coverage comes from the parser library compiling this file and the explicit template instantiations. Useful behavioral tests are parser round-trip tests, directive unparse tests, long-line continuation tests, capitalization/lowercase mode tests, and cases using analyzed expressions. OpenMP/OpenACC canonicalization tests may also exercise this file indirectly by checking the final tree can be emitted coherently.
