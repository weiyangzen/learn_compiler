# Research: sources/gcc/libgomp/testsuite/flock

## Purpose
Implements a tiny locking helper used by the libgomp testsuite when parallel execution needs serialization support. It is deliberately narrow in scope and only supports the exact invocation pattern the make rules expect.

## Important APIs / Data Structures
There are no custom data structures. The script uses Perl's `Fcntl ':flock'`, `open(my $fh, '>&=', 1)`, and `flock($fh, LOCK_EX)` to acquire an exclusive lock on file descriptor 1.

## Control Flow
The script validates that the argument vector is exactly `--exclusive 1`, reopens stdout as a Perl filehandle, and blocks in `flock` until the exclusive lock is acquired. It exits successfully once the lock is held, leaving the descriptor locked for the caller's lifetime.

## Dependencies
Dependencies are limited to a Perl interpreter, the core `strict` and `warnings` pragmas, and the `Fcntl` module for `LOCK_EX`. There is also an implicit dependency on the caller passing fd `1` exactly.

## Integration Points
`Makefile.am` and `Makefile.in` use the configured `FLOCK` helper to decide whether tests can run in multiple shards or must fall back to a single slot. The script is therefore part of the harness rather than a runtime feature of libgomp itself.

## Risks
The helper is intentionally inflexible, so any caller variation beyond `--exclusive 1` fails immediately. Its stdout-only lock model also assumes the surrounding harness preserves the expected descriptor usage, which can break in unusual wrapper environments.

## Test / Build Signals
The file's existence is itself a build signal for whether high-parallel testsuite execution can be serialized safely. In the makefiles from this subset, absence of `FLOCK` reduces `gcc_test_parallel_slots` to 1.
