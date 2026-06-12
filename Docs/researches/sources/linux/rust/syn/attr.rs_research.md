# Research: sources/linux/rust/syn/attr.rs

## Purpose
This file defines syn's syntax tree representation, parsing helpers, and printing support for Rust attributes and structured meta items.

## Important APIs/data structures
Key AST types are `Attribute`, `AttrStyle`, `Meta`, `MetaList`, and `MetaNameValue`. Public methods include `Attribute::path`, `parse_args`, `parse_args_with`, `parse_nested_meta`, `parse_outer`, `parse_inner`, `Meta::path`, `require_path_only`, `require_list`, `require_name_value`, and corresponding `MetaList` parse helpers. Printing-only `FilterAttrs` separates outer and inner attributes.

## Control flow
Parsing outer and inner attributes repeatedly consumes `#` tokens, optional `!`, bracketed content, and a `Meta`. `Meta` parsing reads an outermost path, then chooses list, name-value, or path-only form based on the next token. Name-value parsing preserves simple literal values as `Expr::Lit`, rejects nested attributes, and otherwise parses a full expression. Printing emits `#`, optional `!`, bracketed meta content, paths, delimiters, tokens, equal signs, and expressions.

## Dependencies
The file depends on syn modules for errors, expressions, macro delimiters, meta parsing, parse traits, paths, tokens, and optional quote printing. It uses `proc_macro2::TokenStream` for raw meta-list contents.

## Integration points
Most syn item parsers call `Attribute::parse_outer` or `parse_inner` to attach attributes to syntax nodes. Macro authors use `parse_args` and `parse_nested_meta` to interpret attribute arguments. Printing integrates with quote's `ToTokens` and path printing.

## Risks
Attributes allow highly flexible syntax, so `Meta::List` stores arbitrary tokens and consumers must choose the right parser. Diagnostics depend on careful spans for missing parentheses, unexpected `=`, and empty argument lists. The special handling of `unsafe` as an outermost attribute path and doc comment normalization must track Rust syntax.

## Test/build signals
Feature gates control parsing, printing, full, and derive support. The extensive documentation examples exercise parsing attributes, doc comments, repr parsing, and nested meta handling.
