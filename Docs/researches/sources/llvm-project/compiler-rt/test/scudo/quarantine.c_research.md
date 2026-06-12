# Research: sources/llvm-project/compiler-rt/test/scudo/quarantine.c

## Purpose
tests Scudo allocator behavior for `quarantine`; lit directives include RUN. Source comments indicate: Tests that the quarantine prevents a chunk from being reused right away. Also tests that a chunk will eventually become available again for allocation when the recycling criteria has been met. Finally, tests the.

## Important APIs/Data Structures
Targeted APIs/symbols: `free`, `malloc`, `posix_memalign`, `__sanitizer_get_current_allocated_bytes`. Local functions/classes: `main(int argc, char **argv)`. Data structures/globals detected: `found`, `i`.

## Control Flow
Defined entry/helper units include `main(int argc, char **argv)`. Control flow notable for assertion-based validation, looped exercising.

## Dependencies
direct includes/imports: `<assert.h>`, `<malloc.h>`, `<stdlib.h>`, `<string.h>`, `<sanitizer/allocator_interface.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 123 lines, 4758 bytes. Directive mix: 7 `RUN`. Representative lines: `RUN: %clang_scudo %s -o %t`; `RUN: %env_scudo_opts="QuarantineSizeMb=1:QuarantineSizeKb=64"           not %run %t unused 2>&1`; `RUN: %env_scudo_opts="QuarantineSizeMb=1:QuarantineChunksUpToSize=256"  not %run %t unused 2>&1`; `RUN: %env_scudo_opts="QuarantineSizeKb=0:ThreadLocalQuarantineSizeKb=0"     %run %t zeroquarantine 2>&1`; `RUN: %env_scudo_opts=QuarantineSizeKb=64                                    %run %t smallquarantine 2>&1`; `RUN: %env_scudo_opts=QuarantineChunksUpToSize=256                           %run %t threshold 2>&1`; `RUN: %env_scudo_opts="QuarantineSizeMb=1"                                   %run %t oldquarantine 2>&1`.
