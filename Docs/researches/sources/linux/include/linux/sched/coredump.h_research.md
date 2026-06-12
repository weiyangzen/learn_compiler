# Research: sources/linux/include/linux/sched/coredump.h

## Purpose
Defines dumpability constants and helpers for storing and reading core-dump permissions in `mm_struct` flags.

## Important APIs/Data Structures
Defines `SUID_DUMP_DISABLE`, `SUID_DUMP_USER`, and `SUID_DUMP_ROOT`; provides `__mm_flags_get_dumpable()`, `__mm_flags_set_mask_dumpable()`, `set_dumpable()`, `__get_dumpable()`, and `get_dumpable()`.

## Control Flow
Dumpability is encoded in the low flag word of an `mm_struct`. Callers set masked bits through `set_dumpable()` or the lower-level mask helper, and read them through `get_dumpable()`. The returned value must be compared to the explicit constants rather than treated as a boolean.

## Dependencies
Includes `linux/mm_types.h` and relies on MM flag helpers and `MMF_DUMPABLE_MASK`.

## Integration Points
Used by exec, credential transitions, ptrace/proc permission checks, and core-dump generation to decide whether process memory may be dumped and under which credentials.

## Risks
Treating dumpability as boolean can confuse `SUID_DUMP_USER` and `SUID_DUMP_ROOT`. Direct MM flag manipulation can corrupt unrelated flag bits.

## Test/Build Signals
Build with MM flag helpers available. Runtime signals include setuid/core-dump policy tests, ptrace/proc access checks, and exec credential-transition tests.
