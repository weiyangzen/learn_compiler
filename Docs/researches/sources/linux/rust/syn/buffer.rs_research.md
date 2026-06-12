# Research: sources/linux/rust/syn/buffer.rs

## Purpose
This file implements syn's stable token buffer and copyable cursor abstraction for efficient repeated traversal of a token stream.

## Important APIs/data structures
`TokenBuffer` owns a boxed slice of internal `Entry` values. `Entry` represents groups, identifiers, punctuation, literals, and end markers with offsets. `Cursor<'a>` holds raw pointers to the current entry and scope end plus a lifetime marker. Public cursor methods include `empty`, `eof`, `ident`, `punct`, `literal`, `lifetime`, `group`, `any_group`, `token_stream`, `token_tree`, and `span`.

## Control flow
`TokenBuffer::new2` recursively flattens token trees into entries, storing group start and matching end offsets. `Cursor::create` skips end markers of none-delimited groups unless at the current scope boundary. Accessor methods transparently ignore `Delimiter::None` groups where appropriate, clone current tokens, and return an advanced cursor. Group methods create scoped cursors for group contents and after-group positions using pointer offsets.

## Dependencies
The file depends on syn `Lifetime`, proc_macro2 token types and `extra::DelimSpan`, `std::ptr`, `std::marker::PhantomData`, and `std::cmp::Ordering`. Optional proc-macro support accepts compiler token streams.

## Integration points
Syn's parser infrastructure relies on `Cursor` for speculative parsing, lookahead, span diagnostics, and converting remaining tokens back into `TokenStream`. Lifetime parsing treats joint apostrophe plus ident as one syntactic token.

## Risks
This module contains most of syn's unsafe code. Safety depends on cursor lifetimes remaining tied to the immutable `TokenBuffer`, correct end offsets, and avoiding bumps at EOF. None-delimited group transparency is subtle and affects parser behavior.

## Test/build signals
Parser correctness across syn is the main signal. Feature-gated methods such as `prev_span` and proc-macro construction compile only under their relevant features. Any unsafe offset bug would likely surface as parser misbehavior or memory unsafety.
