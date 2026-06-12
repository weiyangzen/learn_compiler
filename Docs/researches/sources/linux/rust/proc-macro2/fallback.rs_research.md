# Research: sources/linux/rust/proc-macro2/fallback.rs

## Purpose
This file implements the fallback `proc-macro2` token model used when compiler `proc_macro` APIs are unavailable or forced off. It provides token streams, spans, groups, identifiers, literals, parsing, formatting, and source-map support.

## Important APIs/Data Structures
Core structures are `TokenStream`, `TokenStreamBuilder`, `LexError`, `Span`, `Group`, `Ident`, and `Literal`. Optional source-location support uses thread-local `SOURCE_MAP`, `SourceMap`, and `FileInfo`. `FromStr2` wraps compiler parsing with fallback validation when proc-macro support is enabled.

## Control Flow
`TokenStream::from_str_checked` creates a cursor, strips an optional BOM, and parses tokens. Token streams use `RcVec` storage and custom nonrecursive drop to avoid stack overflows for deeply nested groups. Extending or constructing streams normalizes negative literals into punct `-` plus positive literal when needed. Span methods query the fallback source map for byte ranges, line/column positions, source text, joins, and file names. `Group`, `Ident`, and `Literal` implement display/debug behavior close to libproc_macro. Literal constructors build escaped Rust representations for strings, byte strings, chars, C strings, and numeric forms.

## Dependencies
It depends on parser and cursor modules, `RcVec`, public token enums, optional `proc_macro`, optional span-location support, and standard panic/CStr/path facilities depending on cfgs.

## Integration Points
This is the implementation substrate for proc-macro2 outside real procedural macro contexts. Public wrapper types in neighboring modules delegate to these fallback structures.

## Risks
Fallback behavior must closely match compiler token formatting and validation. Source locations are 32-bit and can wrap without invalidation. Unsafe `ptr::read` in `take_inner` and nonrecursive drop logic must preserve ownership. Compiler parsing is prevalidated to avoid poisoning compilation through unrecoverable rustc panics.

## Test/Build Signals
Tests should cover parsing/printing round trips, negative literals, raw identifier validation, string and byte escaping, nested group drop behavior, span joins/source text, fallback force/unforce, and compiler-parse panic handling.
