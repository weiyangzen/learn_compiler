# Research: sources/gcc/libgomp/testsuite/libgomp.c++/target-flex-common.h

## Purpose
Defines lightweight verification macros shared by C++ target/offload tests. The header keeps failure reporting compact while avoiding heavier test-framework dependencies inside device-sensitive code.

## Important APIs / Data Structures
The main interfaces are `VERIFY(EXPR)` and `VERIFY_NON_TARGET(EXPR)`, plus support macros `BL_NOEXCEPT` and `VERIFY_LINE`. `VERIFY` prints a failing expression and line, sets `inner_ok = false`, and jumps to `end`, while `VERIFY_NON_TARGET` prints and returns `false`.

## Control Flow
The header does not execute anything by itself; instead it injects structured failure handling into includers. Its control-flow shape assumes the including function has an `inner_ok` flag and an `end:` label for target-side validation paths.

## Dependencies
It depends on `<cstdio>` and optionally on `__has_builtin(__builtin_LINE)` support, falling back to `__LINE__` otherwise. It also relies on the includer to provide the surrounding variables and labels expected by the macros.

## Integration Points
This header is designed for inclusion by `libgomp.c++` target tests that want the same verification behavior on host and target paths. It is a harness convenience layer, not a runtime component.

## Risks
The macros are intentionally opinionated: includers must match the expected local variable names and labels, or compilation fails in confusing ways. Because they use `goto` and `return`, they can also obscure control flow if reused outside the intended narrow test pattern.

## Test / Build Signals
The explicit split between `VERIFY` and `VERIFY_NON_TARGET` is the main signal that host and device paths are tested differently. There are no standalone `dg-*` directives because it is a shared header.
