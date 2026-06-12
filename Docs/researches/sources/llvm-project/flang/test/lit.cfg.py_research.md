# Research: sources/llvm-project/flang/test/lit.cfg.py

## Purpose
Main lit configuration for Flang regression tests, defining suffixes, tool substitutions, features, environment, and platform-specific behavior.

## Important APIs/Data Structures
Important objects are `config`, `llvm_config`, `ToolSubst`, `FindTool`, target feature sets, `%flang`, `%flang_fc1`, `%not_todo_cmd`, `%openmp_flags`, and f128/runtime substitutions.

## Control Flow
The script/config validates inputs, sets up paths and substitutions, then performs line-oriented processing or lit configuration. Failures are reported with explicit messages and nonzero process status so lit can surface them.

## Dependencies
Depends on Python standard library modules and lit/LLVM testing helpers where applicable. Test scripts depend on a built Flang frontend path and temporary directories for generated output.

## Integration Points
Integrated into lit `RUN:` lines or lit suite startup. These files define how regression tests invoke Flang tools and compare compiler output to source annotations.

## Risks
Risks include regex drift as diagnostics or MLIR text change, path handling differences in standalone builds, and brittle whitespace/comment normalization in expected-output comparisons.

## Test/Build Signals
Signals are lit startup without configuration errors and tests producing `PASS`/`FAIL` consistently. For scripts, focused smoke checks use a known annotated source and a built `%flang_fc1`.
