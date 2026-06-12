# Research: sources/llvm-project/compiler-rt/test/tsan/libcxx/lit.local.cfg.py

## Purpose
Applies directory-local lit configuration so this subset is only enabled when its platform or runtime feature assumptions match the current test target.

## Important APIs/Data Structures
- Declared/defined symbols: `getRoot`, `root`.

## Control Flow
The file executes at lit configuration load time and may mark the directory unsupported based on feature predicates.

## Dependencies
- No nontrivial dependency is declared beyond the compiler/runtime context supplied by the parent TSan lit configuration.

## Integration Points
- Integration is through the compiler-rt TSan lit suite: the source is compiled with TSan instrumentation and observed through process output/exit status.

## Risks
- The main risk is semantic drift in TSan interceptors or report text causing FileCheck expectations to become stale.

## Test/Build Signals
- This file has no explicit lit directives in its own body; its signal comes from consumers or the surrounding lit configuration.
