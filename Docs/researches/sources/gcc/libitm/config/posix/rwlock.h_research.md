# Research: sources/gcc/libitm/config/posix/rwlock.h

## Purpose
Declares the portable pthread-based `gtm_rwlock` type used when libitm cannot or does not use the Linux futex implementation. The header documents the lock’s semantic model and field-order constraints.

## Important APIs/Data Structures
The main structure is `class gtm_rwlock` with summary bits `a_writer`, `w_writer`, and `w_reader`; atomic members `summary` and `htm_fastpath`; three pthread synchronization objects; and reader/writer counters. Public APIs mirror the Linux version: `read_lock`, `read_unlock`, `write_lock`, `write_unlock`, `write_upgrade`, `write_upgrade_finish`, plus the inline HTM helpers.

## Control Flow
The inline helpers allow relaxed checks of whether HTM fast-path execution is allowed based on `summary` and `htm_fastpath`. Full locking behavior is implemented in `config/posix/rwlock.cc`.

## Dependencies
Includes `<pthread.h>` and `local_atomic`, and forward-declares `gtm_thread`. Consumers include `beginend.cc` and any target headers that enable HTM fast paths through the shared `htm_fastpath` field.

## Integration Points
This header is the portable synchronization contract for serial-mode transactions. It matches the Linux header semantically so `beginend.cc` and HTM-aware target code can use either implementation transparently.

## Risks
The documented requirement that `summary` remain first and `htm_fastpath` second is easy to violate during refactoring. Since the class is used in low-level concurrency code, structural mistakes often turn into runtime hangs rather than compilation failures.

## Test/Build Signals
Non-Linux or pthread-only builds are the key build signal. Runtime stress tests with readers, writers, upgrades, and HTM gating validate that the portable lock preserves the intended semantics.
