# Research: sources/gcc/libgo/runtime/go-matherr.c

## Purpose
This file supplies a Go-compatible `matherr` implementation for platforms whose libc math functions report exceptional cases through that legacy hook.

## Important APIs/Data Structures
The central API is `int matherr(struct exception* e)`, compiled only when `HAVE_MATHERR` and `HAVE_STRUCT_EXCEPTION` are available. It uses `e->type`, `e->name`, `e->arg1`, `e->arg2`, and `e->retval` to override libc behavior for functions like `acos`, `asin`, `atan2`, `log`, `log10`, `pow`, and `sqrt`.

## Control Flow
The function first rejects non-`DOMAIN` exceptions. It then dispatches on the math function name, synthesizing Go-expected results such as NaN, infinity, or signed `PI` in special cases, and returns `1` only when it handled the exception itself.

## Dependencies
It depends on libc’s `matherr`/`struct exception` mechanism, standard math helpers like `copysign` and `modf`, and configure-time feature detection.

## Integration Points
This is a compatibility shim so gccgo’s libc-backed math implementation behaves like the Go `math` package expects on platforms with `matherr`, notably older Solaris-style environments.

## Risks
Mixed Go/C programs may want different `matherr` semantics, and the comment acknowledges that conflict. The file also hard-codes behavior for a specific set of functions, so divergence from Go’s math semantics would need careful auditing here.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
