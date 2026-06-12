# Research: sources/linux/fs/proc/cpuinfo.c

## Purpose
`cpuinfo.c` implements `/proc/cpuinfo` as a proc entry backed by architecture-provided seq operations.

## Important APIs/Data Structures
The file declares external `cpuinfo_op`, defines `cpuinfo_open()`, `cpuinfo_proc_ops`, and `proc_cpuinfo_init()`. `cpuinfo_proc_ops` uses proc iterated reads through `seq_read_iter`, `seq_lseek`, and `seq_release`, and marks the entry with `PROC_ENTRY_PERMANENT`.

## Control Flow
At `fs_initcall`, `proc_cpuinfo_init()` creates `/proc/cpuinfo` with `proc_create()`. Opening the file calls `cpuinfo_open()`, which delegates to `seq_open(file, &cpuinfo_op)`. All actual CPU enumeration and formatting occurs in the architecture-supplied `cpuinfo_op`.

## Dependencies
The file depends on procfs, seq_file, cpufreq headers, and a linked architecture implementation of `cpuinfo_op`.

## Integration Points
This is the generic procfs wrapper around architecture CPU information. It contributes a permanent root-level proc entry and relies on architecture code for the ABI content.

## Risks
The wrapper is small, so the main risk is integration mismatch with architecture-provided `cpuinfo_op`. Because the entry is permanent, removal paths should not target it. ABI expectations for `/proc/cpuinfo` are architecture-specific but heavily consumed by userspace.

## Test/Build Signals
Build signals are successful link against an architecture `cpuinfo_op`. Runtime signals include `/proc/cpuinfo` opening, iterating all CPUs through seq_file, supporting lseek, and remaining present as a permanent proc entry.
