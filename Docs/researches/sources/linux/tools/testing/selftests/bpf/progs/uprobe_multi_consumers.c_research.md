# Research: sources/linux/tools/testing/selftests/bpf/progs/uprobe_multi_consumers.c

## Purpose
This program tests multiple consumers attached to the same uprobe.multi and uprobe.session hooks. It verifies that separate BPF programs can observe the same user probe stream without interfering.

## Important APIs and Data Structures
The file defines four probe handlers, `uprobe_0` through `uprobe_3`, with normal multi-uprobe and session sections. It uses simple global state to count or mark invocations.

## Control Flow
Each handler runs independently when the shared attach point fires and updates its corresponding result. Session handlers participate in entry/return session semantics, while regular multi-uprobe handlers observe direct entries.

## Dependencies
The source depends on tracing macros, BPF kfunc declarations, and optional verifier helpers from `bpf_misc.h`.

## Integration Points
Userspace attaches multiple links to the same user function set and checks that all consumers report hits.

## Risks
The test is sensitive to link lifetime and consumer ordering. A failure in one attachment must not mask whether the others executed.

## Test/Build Signals
Successful load of all handlers and nonzero per-consumer hit results after target invocation are expected.
