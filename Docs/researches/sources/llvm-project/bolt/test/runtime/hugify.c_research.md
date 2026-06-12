# Research: sources/llvm-project/bolt/test/runtime/hugify.c

## Purpose
This runtime test verifies BOLT's `--hugify` option for both non-PIE and PIE binaries.

## Important APIs/data structures
The program is a simple `main` printing `Hello world`. The important generated symbols are `__hot_start`, `__hot_end`, `__bolt_hugify_start_program`, and `__bolt_runtime_start`.

## Control flow
Runtime control flow is trivial: `main` prints and returns zero. BOLT adds runtime mapping support around hot text when hugification is requested.

## Dependencies
The test requires `system-linux` and `bolt-runtime`, `%clang`, `llvm-bolt`, `llvm-nm`, and `FileCheck`.

## Integration points
It integrates with BOLT runtime support, hot text symbol emission, PIE/non-PIE output handling, and `--lite=0`.

## Risks
Incorrect runtime insertion can disturb startup or symbol ordering. Hugify must work across relocation models.

## Test/build signals
`llvm-nm` must show the expected hot and runtime symbols, and both PIE and non-PIE bolted binaries must print `Hello world`.
