# Research: sources/linux/tools/perf/util/jit.h

## Purpose
Declares perf JIT dump processing and injection entry points.

## Important APIs/Data Structures
Public APIs are `jit_process()` for handling a detected jitdump mmap during perf inject/report-style processing and `jit_inject_record()` for record injection by filename. It forward-uses perf session, perf data, machine, pid/tid, and byte-count types.

## Control Flow
Consumers pass mmap filename and pid/tid to `jit_process`; if the mmap is a jitdump marker, implementation parses the dump, creates synthetic ELF/MMAP2 records, and reports bytes written.

## Dependencies
Depends on `data.h` for `struct perf_data` and perf integer typedefs; other types are intentionally forward-visible through included perf headers.

## Integration Points
Used by JIT-aware perf inject paths and mmap event handling to replace JIT code markers with symbolizable DSOs.

## Risks
Callers must interpret return values carefully: non-marker, processed marker, and strip-anon decisions are different outcomes. Namespace and pid correctness are delegated to implementation.

## Test/Build Signals
Build signal is successful linkage with `jitdump.c` or another provider. Runtime validation uses perf inject on data containing `/jit-<pid>.dump` mappings and checks generated jitted ELF mappings and byte counts.
