# Research: sources/linux/tools/lib/python/kdoc/kdoc_re.py

## Purpose
Provides a small cached regular-expression wrapper used throughout the Python kernel-doc tooling.

## Important APIs/Data Structures
`KernRe` wraps `re.compile()` and exposes `match()`, `search()`, `finditer()`, `findall()`, `split()`, `sub()`, `group()`, and `groups()`. The module-level `re_cache` dictionary stores compiled regex objects by pattern string when caching is enabled. `__add__()` concatenates two `KernRe` patterns and combines flags.

## Control Flow
Construction records cache preference and compiles or reuses a regex. Match/search methods update `last_match`, and later `group()`/`groups()` read from that stored match object. `__repr__()` reconstructs a readable constructor form with common flags.

## Dependencies
Uses Python `re` only. It is imported by parser and transformation code.

## Integration Points
Kernel-doc modules use `KernRe` to keep Perl-port-style regex declarations compact and to reduce repeated compilation cost in hot parser paths.

## Risks
Cache keys ignore flags, so the same pattern with different flags could incorrectly reuse a compiled regex if both are cached. `group()` assumes a successful previous match/search. `__add__()` assumes the other object has compatible `cache` and `regex` attributes.

## Test/Build Signals
Unit tests should cover cache reuse, different flags, concatenation, `last_match` behavior, substitution, split/find APIs, and failure cases where `group()` is called without a match.
