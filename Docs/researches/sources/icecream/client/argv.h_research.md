# Research: sources/icecream/client/argv.h

## Purpose

This header is the narrow public interface for the client's argv utilities. Its job is to make response-file expansion callable from both C and C++ code without exposing the implementation details in `argv.c`.

## Important APIs/data structures

The entire API surface is `expandargv(int *argcp, char ***argvp)` and `freeargv(char **vector)`, wrapped in `extern "C"` guards when compiled as C++.

## Control flow

There is no runtime control flow in the header itself. Its effect is declarative: include it, call the two functions, and link against the implementation in `argv.c` through `libclient.a`.

## Dependencies

It depends only on the compiler's C/C++ preprocessing model and on the implementation object built from `argv.c`.

## Integration points

The header is listed under `noinst_HEADERS` in `client/Makefile.am`, so it is part of the internal client-module contract rather than a separately installed public API.

## Risks

The header is intentionally tiny, which is good, but any signature drift between this file and `argv.c` would be painful because the implementation is compiled as C and consumed from C++.

## Test/build signals

Its signal is build-time: successful compilation and linkage of users that include it against `argv.c`.
