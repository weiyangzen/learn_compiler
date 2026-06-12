# Research: sources/llvm-project/flang/lib/Parser/misc-parsers.h

## Purpose
This header collects small parser templates and shared constexpr parser fragments used across the per-type Fortran parser implementation files.

## Important APIs/data structures
- `nonemptyList(p)` parses comma-separated lists with at least one element.
- `nonemptyList(error, p)` wraps the list parser with a custom failure message.
- `optionalList(p)` parses an optional comma-separated list and returns an empty list by default.
- Shared parsers include `keyword`, `block`, `listOfNames`, `star`, and attribute-token parsers such as `allocatable`, `contiguous`, `optional`, `pointer`, `protectedAttr`, and `save`.
- Helpers `singletonList()` and `presentOptional()` adapt single parsed values into common container shapes.

## Control flow
All definitions are constexpr parser compositions. List helpers delegate to `nonemptySeparated`, `withMessage`, and `defaulted`. `block` recursively references `executionPartConstruct`, making it the common parser for construct bodies. The simple keyword and attribute parsers construct parse-tree wrapper nodes from token matches.

## Dependencies
- Includes `basic-parsers.h`, `token-parsers.h`, and `type-parsers.h` for combinators and token parsers.
- Includes `flang/Parser/message.h` and `flang/Parser/parse-tree.h` for diagnostic text and parse-tree node types.

## Integration points
- Used by declaration, expression, executable, I/O, and OpenACC parser files for list syntax and common grammar fragments.
- `block` is central to nested executable constructs such as `IF`, `DO`, OpenACC block constructs, and derived parser bodies.
- `singletonList` and `presentOptional` support grammar alternatives that share parse-tree representation but accept both scalar and list forms.

## Risks
- Because `block` is a shared recursive entry point, changing it affects many constructs.
- List helpers standardize comma handling; subtle changes can alter accepted syntax across the grammar.
- Attribute parser names are generic and rely on namespace scope, so new additions should avoid collisions with parse-tree type names and token parsers.

## Test/build signals
- Broad parser test suites are needed because this header is included by many grammar partitions.
- Targeted tests should exercise optional lists, required-list error messages, and nested construct bodies.
- Build time and template diagnostics can regress if helper signatures become more complex.
