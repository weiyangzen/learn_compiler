# Research: sources/llvm-project/compiler-rt/test/scudo/dealloc-race.c

## Purpose
tests Scudo allocator behavior for `dealloc-race`; lit directives include RUN. Source comments indicate: This test attempts to reproduce a race condition in the deallocation path when bypassing the Quarantine. The old behavior was to zero-out the chunk header after checking its checksum, state & various other things, but that.

## Important APIs/Data Structures
Targeted APIs/symbols: `fork`, `free`, `malloc`, `pthread_create`, `pthread_join`, `pthread_mutex_lock`, `pthread_mutex_unlock`. Local functions/classes: `child(void)`, `main(int argc, char **argv)`. Data structures/globals detected: `kNumThreads`, `go`, `i`, `kChildren`, `status`.

## Control Flow
Defined entry/helper units include `child(void)`, `main(int argc, char **argv)`. Control flow notable for thread creation, process forking, looped exercising.

## Dependencies
direct includes/imports: `<pthread.h>`, `<stdlib.h>`, `<sys/types.h>`, `<sys/wait.h>`, `<unistd.h>`; LLVM lit substitutions/FileCheck drive compilation and execution; Scudo allocator runtime and allocator options.

## Integration Points
Temporary paths and `%run`/`%clang` substitutions connect it to the LLVM test runner.

## Risks
timing or concurrency-sensitive behavior; fragile diagnostic text or stderr/stdout matching; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 69 lines, 1934 bytes. Directive mix: 2 `RUN`. Representative lines: `RUN: %clang_scudo %s -O2 -o %t`; `RUN: %env_scudo_opts="QuarantineChunksUpToSize=0" %run %t 2>&1`.
