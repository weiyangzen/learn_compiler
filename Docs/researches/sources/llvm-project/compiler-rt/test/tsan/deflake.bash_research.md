# Research: sources/llvm-project/compiler-rt/test/tsan/deflake.bash

## Purpose
Provides a shell helper for repeatedly running flaky ThreadSanitizer tests and surfacing intermittent failures from command output.

## Important APIs/Data Structures
- Declared/defined symbols: `THRESHOLD`, `OUT`.

## Control Flow
The script parses command-line arguments, repeatedly invokes the requested test command, and stops or reports when a failing iteration exposes non-determinism.

## Dependencies
- No nontrivial dependency is declared beyond the compiler/runtime context supplied by the parent TSan lit configuration.

## Integration Points
- Integration is through the compiler-rt TSan lit suite: the source is compiled with TSan instrumentation and observed through process output/exit status.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- This file has no explicit lit directives in its own body; its signal comes from consumers or the surrounding lit configuration.
