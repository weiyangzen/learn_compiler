# Research: sources/llvm-project/compiler-rt/test/orc/lit.cfg.py

## Purpose
This file is a ORC runtime lit configuration. It selects platform or architecture features, substitutions, and unsupported conditions for llvm-jitlink and ORC runtime tests.

## Important APIs/data structures
defines or references key symbols `config.name`, `config.test_source_root`, `config.available_features.add`, `config.orc_test_target_os`, `config.test_target_is_host_executable`, `config.compiler_rt_obj_root`, `config.substitutions.append`, `build_invocation`, `config.suffixes`, `config.excludes`; mutates `config.available_features`; sets `config.unsupported` gates; adds lit substitutions.
High-signal call sites or macros include `append`, `join`, `build_invocation`, `add`, `dirname`, `check_output`, `startswith`, `warning`.

## Control flow
Execution is lit-configuration time: conditional feature/platform checks, unsupported-suite gating, substitution registration, external tool probing, then the surrounding test suite inherits those decisions.

## Dependencies
Depends on `%clangxx`, `%clang_cl`, `%clang`, `%llvm_jitlink`, `%lli_orc_jitlink`, `%orc_rt_executor`, `not`, `env`, `%ar`, `libunwind`, `orc_rt`.

## Integration points
Integrates at lit discovery time by adding available features, substitutions, or unsupported markers that downstream ORC test cases rely on.

## Risks
the main risk is silent drift between this minimal fixture and the runtime behavior it is meant to pin down.

## Test/build signals
No inline lit directives are present; this file is consumed as support input or suite configuration rather than as a standalone test command stream. No FileCheck patterns are embedded in this file.
