# Research: sources/linux/rust/syn/classify.rs

## Purpose
This file contains helper classifiers that decide how expressions and types should be printed or parsed in ambiguous syntactic contexts.

## Important APIs/data structures
Important functions include `requires_semi_to_be_stmt`, `requires_comma_to_be_match_arm`, `trailing_unparameterized_path`, `expr_leading_label`, and `expr_trailing_brace`. Several nested helpers inspect final path segments, trait bounds, return types, and verbatim token streams.

## Control flow
The functions use exhaustive matches over syn `Expr` and `Type` enums. Some classifiers loop down the rightmost or leftmost syntactic child until they can decide whether a semicolon, comma, brace, unparameterized path, or leading label is present. Verbatim token handling checks the delimiter of the last token group.

## Dependencies
The file conditionally depends on syn expression, type, generics, path, and punctuated types, plus `proc_macro2::{Delimiter, TokenStream, TokenTree}` and `std::ops::ControlFlow`.

## Integration points
Syn printing code uses these classifiers to decide whether generated Rust needs separators or disambiguating syntax. They help preserve valid output when printing match arms, statements, trailing type paths, labeled loops/blocks, and expressions ending in braces.

## Risks
The matches must be updated whenever syn adds expression or type variants. Misclassification can produce invalid or needlessly parenthesized Rust. Feature gates mean behavior only exists for relevant full or printing builds.

## Test/build signals
Compile-time exhaustiveness is a useful signal when enum variants change. Printing tests for statements, match arms, function types, trait objects, macros, and verbatim tokens validate behavior.
