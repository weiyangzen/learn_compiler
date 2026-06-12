# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/ksyms.c

## Purpose
Tests BPF access to kernel symbols from kallsyms and validates selected symbol addresses and BTF-size observations.

## Important APIs/Data Structures
Uses `test_ksyms.skel.h`, `stat`, helper lookups for `bpf_link_fops`, `bpf_link_fops1`, and `__per_cpu_start`, plus skeleton data fields such as `out__bpf_link_fops`, `out__bpf_link_fops1`, `out__btf_size`, and `out__per_cpu_start`.

## Control Flow
The test first resolves kernel symbols and stats the kernel BTF file, then opens, loads, and attaches the skeleton. After attachment, it compares BPF-observed symbol values against userspace-resolved expectations.

## Dependencies
Depends on kallsyms readability, kernel BTF availability, and generated BPF code that references the tested ksyms. Some symbols may be optional, and the test distinguishes missing symbols from hard lookup failures.

## Integration Points
Integrates userspace symbol discovery with BPF-side ksym relocation and runtime reporting through skeleton data sections.

## Risks
Kernel configuration can hide or rename symbols. The test must treat expected optional absences differently from broken ksym relocation.

## Test/Build Signals
Signals include successful kallsyms/BTF stat checks, skeleton open/load/attach success, exact match for `bpf_link_fops`, zero for missing `bpf_link_fops1`, BTF size equality, and per-CPU symbol address equality.
