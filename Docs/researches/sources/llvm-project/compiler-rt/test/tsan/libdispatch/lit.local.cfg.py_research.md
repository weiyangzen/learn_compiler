# Research: sources/llvm-project/compiler-rt/test/tsan/libdispatch/lit.local.cfg.py

## Purpose
Applies directory-local lit configuration so this subset is only enabled when its platform or runtime feature assumptions match the current test target.

## Important APIs/Data Structures
- Declared/defined symbols: `getRoot`, `root`, `additional_cflags`.

## Control Flow
The file executes at lit configuration load time and may mark the directory unsupported based on feature predicates. It mutates lit substitutions so later RUN lines expand to the intended compiler, runtime, and helper commands. It inspects or extends `config.available_features` to gate tests.

## Dependencies
- No nontrivial dependency is declared beyond the compiler/runtime context supplied by the parent TSan lit configuration.

## Integration Points
- Passes sanitizer options through the lit environment to select diagnostic behavior.

## Risks
- Depends on libdispatch and Blocks support; missing runtime features should be handled by lit gating.

## Test/Build Signals
- Builds through the TSan lit compiler substitution, so compile and link failures are part of the signal.
