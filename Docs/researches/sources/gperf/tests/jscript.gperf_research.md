# Research: sources/gperf/tests/jscript.gperf

## Purpose

This file is a JavaScript keyword example that goes beyond raw table generation by adding a wrapper lookup function. It shows how gperf output can be embedded inside a small hand-written API layer.

## Important APIs/data structures

The important pieces are `struct js_keyword { char * name; int token; }` and the trailing `int js_keyword_lookup(register const char *str, register int len)` wrapper. The wrapper converts a `js_kw_lookup` table hit into either a token or the fallback `TK_IDENT`.

## Control flow

The file has both data and post-`%%` C code. The intended gperf invocation is documented in the prologue comment with custom names `js_kw_hash` and `js_kw_lookup`, after which the hand-written wrapper becomes the externally consumed API.

## Dependencies

It depends on gperf, external token constants like `TK_ABSTRACT` and `TK_IDENT`, and the chosen custom symbol names in the prologue comment.

## Integration points

No visible make target in `Makefile.in` consumes it, so its primary integration role here is as a richer example of composing generated lookup code with hand-written interface logic.

## Risks

The file omits a semicolon after the struct in the checked-in text, so downstream use relies on the exact gperf parsing context. It also depends on external token constants not declared locally.

## Test/build signals

There is no direct automated signal in the listed subset; the practical signal is whether a manual gperf invocation still produces compilable code around `js_keyword_lookup`.
