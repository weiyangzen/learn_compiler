# Research: sources/llvm-project/compiler-rt/test/scudo/random_shuffle.cpp

## Purpose
tests Scudo allocator behavior for `random_shuffle`; lit directives include RUN. Source comments indicate: Tests that the allocator shuffles the chunks before returning to the user..

## Important APIs/Data Structures
Targeted APIs/symbols: `new`, `printf`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `alloc_size`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for looped exercising.

## Dependencies
direct includes/imports: `<stdio.h>`, `<stdlib.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
allocator-size/alignment assumptions across runtimes; locale/libc formatting differences.

## Test/Build Signals
Source size: 23 lines, 802 bytes. Directive mix: 9 `RUN`. Representative lines: `RUN: %clangxx_scudo %s -o %t`; `RUN: rm -rf %t-dir/random_shuffle_tmp_dir`; `RUN: mkdir -p %t-dir/random_shuffle_tmp_dir`; `RUN: %run %t 100 > %t-dir/random_shuffle_tmp_dir/out1`; `RUN: %run %t 100 > %t-dir/random_shuffle_tmp_dir/out2`; `RUN: %run %t 10000 > %t-dir/random_shuffle_tmp_dir/out1`; `RUN: %run %t 10000 > %t-dir/random_shuffle_tmp_dir/out2`; `RUN: not diff %t-dir/random_shuffle_tmp_dir/out?`.
