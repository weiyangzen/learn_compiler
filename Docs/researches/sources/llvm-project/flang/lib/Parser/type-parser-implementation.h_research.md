# Research: sources/llvm-project/flang/lib/Parser/type-parser-implementation.h

## Purpose

`type-parser-implementation.h` provides the macros that turn grammar combinator expressions into concrete `Parser<T>::Parse()` specializations. It is included by parser implementation files that define per-parse-tree-type parsers.

## Important APIs and Data Structures

- `TYPE_PARSER(pexpr)` specializes `Parser<resultType>::Parse(ParseState&)` using the result type inferred from `attempt(pexpr)`.
- `TYPE_CONTEXT_PARSER(contextText, pexpr)` wraps a parser expression in `CONTEXT_PARSER()` before passing it to `TYPE_PARSER`.
- The macros undefine the placeholder definitions from `type-parsers.h` and replace them with implementation definitions.

## Control Flow

Parser definition files include `type-parser-implementation.h`, then call `TYPE_PARSER(...)` or `TYPE_CONTEXT_PARSER(...)`. Each macro emits a template specialization whose body creates a `static constexpr` parser expression and invokes `parser.Parse(state)`. `TYPE_CONTEXT_PARSER` adds instrumented context and diagnostic context around the expression.

## Dependencies

The header depends on `type-parsers.h`, `Parser<T>`, `ParseState`, parser combinator result-type conventions, `attempt()`, and `CONTEXT_PARSER()`. It also documents a workaround for a g++ `decltype` issue with overloaded alternative operators.

## Integration Points

Every grammar implementation file that defines `Parser<T>::Parse()` specializations relies on these macros, including `program-parsers.cpp`. The header is the bridge between declarative grammar expressions and concrete static parser entry points declared in `type-parsers.h`.

## Risks

Macro expansion determines the specialization target from the parser expression's result type, so mismatched expression results define the wrong parser or fail compilation. The static constexpr parser object assumes parser expressions are immutable and safe to share. Changes to combinator result-type inference can ripple through all grammar files.

## Test and Build Signals

The main signal is a successful parser build across all grammar implementation files. Additional signals include context-aware diagnostics appearing for `TYPE_CONTEXT_PARSER` productions and no duplicate or missing `Parser<T>::Parse()` specializations after grammar edits.
