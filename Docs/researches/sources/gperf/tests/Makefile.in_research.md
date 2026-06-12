# Research: sources/gperf/tests/Makefile.in

## Purpose

This is the orchestration file for the `sources/gperf/tests` subset. Its job is to generate code from the fixture `.gperf` files, compile small harnesses, run them, and diff either behavior transcripts or generated source against expected outputs.

## Important APIs/data structures

The important interfaces are make targets and variables: `GPERF`, `CC`, `CXX`, `CPPFLAGS`, `LDFLAGS`, `check`, `extracheck`, `check-c`, `check-ada`, `check-modula3`, `check-pascal`, `check-lang-utf8`, `check-lang-ucs2`, `check-smtp`, `check-test`, `check-large`, and `check-lang-syntax`. `VALIDATE` packages the environment for the helper script `validate`.

## Control flow

Top-level `check` fans out into targeted smoke tests. Some targets generate lookup tables and verify runtime behavior through `test.c` or `test2.c`; others compare emitted C source to `.exp` files; `check-lang-syntax` repeatedly invokes `validate` over `jstest*.gperf` with a wide option matrix.

## Dependencies

It depends on a configured build environment from `configure.ac`, the `../src/gperf` binary, host C and C++ compilers, the shell tools used in recipes (`sed`, `tr`, `diff`), and the many `.exp` files referenced in recipes even though those expected files are outside the requested subset.

## Integration points

Every listed gperf test fixture integrates here if it has active automation. The file is also the bridge between raw `.gperf` corpora and executable harnesses such as `test.c`, `test2.c`, `smtp.gperf`, and `validate`.

## Risks

The file mixes behavioral tests and codegen text diffs, so line-ending normalization and path rewriting matter. It also embeds many option combinations directly in recipes, which can make refactors brittle and failures noisy.

## Test/build signals

The build signals are target-specific recipe success plus exact `diff` matches. `check` and `extracheck` are the aggregate gates for this subset.
