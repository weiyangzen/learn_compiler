# Research: sources/llvm-project/clang/test/Driver/tls-size.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/tls-size.c`
Purpose: tests AArch64 ELF-only `-mtls-size=` parsing and target gating. Important accepted values are `12/24/32/48`, while unsupported targets and invalid integral values must diagnose. Integration role is frontend validation of a backend TLS-model parameter. Risk: narrow but ABI-sensitive.
