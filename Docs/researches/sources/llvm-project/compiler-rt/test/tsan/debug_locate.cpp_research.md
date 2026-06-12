# Research: sources/llvm-project/compiler-rt/test/tsan/debug_locate.cpp

## Purpose
checks ThreadSanitizer debug diagnostics, metadata lookup, or debug-only reporting paths in `debug_locate.cpp`.

## Important APIs/Data Structures
- Declared/defined symbols: `main`, `type`.
- Shared/static state includes `long global_var`, `long stack_var`, `char name[128]`.
- Important runtime APIs exercised: `__tsan`, `free`, `malloc`.
- Uses TSan interface entry points directly, so names and argument semantics are part of the test contract.

## Control Flow
Key execution symbols are `main`, `type`. `main` sets up the test state, starts the interesting concurrent or runtime operation, waits for completion, and prints/returns in a form checked by FileCheck. The core path is built around calls to `__tsan`, `free`, `malloc`.

## Dependencies
- system/library include(s): `stdio.h`, `stdlib.h`
- ThreadSanitizer public interface hooks
- lit RUN pipeline: %clangxx_tsan -O0 %s -o %t; %run %t 2>&1 | FileCheck %s

## Integration Points
- FileCheck patterns encode the runtime contract for this test.
- The parent TSan lit configuration supplies `%clang_tsan`/`%clangxx_tsan`, `%run`, `%env_tsan_opts`, and related substitutions used by RUN lines.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- Directive summary: CHECK=6, RUN=2.
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
- Runtime behavior is checked by executing the compiled binary under lit `%run`.
