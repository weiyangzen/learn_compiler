# Research: sources/llvm-project/lld/test/ELF/common-archive-lookup.s

## Purpose
Covers archive and start-lib lookup rules for Fortran COMMON blocks, strong BLOCK DATA definitions, weak definitions, and LTO bitcode equivalents.

## Important APIs/Data Structures
Defines split-file assembly and LLVM IR members for `block`: tentative `.comm`, strong `.data`, weak `.data`, and LLVM IR `common`/`global`/`weak` globals. Uses PowerPC64LE TOC references and the lld `--fortran-common` option.

## Control Flow
`split-file` creates object and bitcode sources, then multiple links compare archive extraction, `--start-lib` behavior, duplicate symbol diagnostics, default `--no-fortran-common` behavior, LTO assembly emission, and `-y block` tracing for weak members.

## Dependencies
Requires PowerPC support, `split-file`, `llvm-mc`, `llvm-ar`, `llvm-as`, `ld.lld`, `llvm-objdump`, `llvm-readobj`, and `FileCheck`.

## Integration Points
Targets lld's archive member extraction, lazy symbol resolution, COMMON versus defined-symbol precedence, bitcode symbol summary handling, map output, and Fortran compatibility mode.

## Risks
Incorrect extraction can choose a zero-filled COMMON instead of initialized BLOCK DATA, extract weak definitions unnecessarily, miss duplicate symbols, or diverge between object and LTO paths.

## Test/Build Signals
Passing checks include initialized `.data` bytes for `block`, `.bss` fallback without Fortran common mode, duplicate `block` errors in bad orderings, map rows for archive members, and LTO assembly defining `block` with size 20.
