# Research: sources/linux/tools/testing/selftests/powerpc/syscalls/ipc.h

## Purpose
X-macro list of unmuxed System V IPC syscall numbers used by the IPC syscall test harness. This file has 48 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
This file is mostly declarative; its important surface is the small set of macros included by neighboring assembly or build rules.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: no explicit includes. Additional dependencies: PowerPC syscall numbers and kernel interfaces exposed through headers or procfs.

## Integration Points
Integrates with the syscall kselftest group and kernel ABI entry points, using direct syscall invocation to avoid libc wrappers hiding architecture behavior.

## Risks
parent/child synchronization must avoid races and must clean up children and IPC resources on failure.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header.
