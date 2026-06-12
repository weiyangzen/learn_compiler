# Research: sources/llvm-project/compiler-rt/test/orc/TestCases/Linux/ppc64/lit.local.cfg.py

## Purpose
This file is a ORC runtime lit configuration for Linux/ppc64. It selects platform or architecture features, substitutions, and unsupported conditions for llvm-jitlink and ORC runtime tests. Source comments note: TODO: jitlink for ppc64/powerpc64 hasn't been well tested yet. We should support it in the future.

## Important APIs/data structures
defines or references key symbols `config.unsupported`; sets `config.unsupported` gates.

## Control flow
Execution is lit-configuration time: conditional feature/platform checks, unsupported-suite gating, then the surrounding test suite inherits those decisions.

## Dependencies
Dependencies are implicit in the compiler-rt lit harness and the platform assembler/linker selected by the parent suite.

## Integration points
Integrates at lit discovery time by adding available features, substitutions, or unsupported markers that downstream ORC test cases rely on.

## Risks
the main risk is silent drift between this minimal fixture and the runtime behavior it is meant to pin down.

## Test/build signals
No inline lit directives are present; this file is consumed as support input or suite configuration rather than as a standalone test command stream. No FileCheck patterns are embedded in this file.
