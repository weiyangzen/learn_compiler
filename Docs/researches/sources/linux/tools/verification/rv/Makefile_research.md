# Research: sources/linux/tools/verification/rv/Makefile

## Purpose

The RV Makefile builds the `rv` runtime verification user-space tool inside the Linux tools build system.

## Important APIs/Data Structures

Important variables include `srctree`, `OUTPUT`, `RV`, `RV_IN`, `VERSION`, `DOCSRC`, feature-test variables, `CFLAGS`, and targets `all`, `static`, pattern `rv.%`, `$(RV_IN)`, and `clean`.

## Control Flow

The Makefile discovers the source tree, includes common tools build rules, conditionally runs feature checks, includes config and install/doc rules, builds `rv-in.o` through `tools/build`, and links `rv` or `rv-static` with external trace libraries.

## Dependencies

It depends on Linux tools build infrastructure, `Makefile.rv`, `Makefile.config`, libtraceevent/libtracefs detection, a compiler, and generated fixdep support.

## Integration Points

It integrates RV sources under `src/` with the common kernel tools build and documentation install targets.

## Risks

Feature checks are skipped for non-config targets only; missing trace libraries stop normal builds. `OUTPUT` and `subdir` path handling must match parent make invocations.

## Test/Build Signals

Successful `make` produces `rv`; `make static`, `make clean`, and dependency failure messages are the primary build signals.
