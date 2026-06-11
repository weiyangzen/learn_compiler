# Research: sources/llvm-project/clang/test/Driver/tls-dialect.c

Source group: `group-005819-7170f58a472f`
Grouped report: `Docs/researches/groups/group-005819-7170f58a472f_research.md`

## `sources/llvm-project/clang/test/Driver/tls-dialect.c`
Purpose: verifies `-mtls-dialect=` support and defaults across LoongArch, RISC-V, x86_64, Android, and Fuchsia, including LTO plugin forwarding. Important outputs are `-enable-tlsdesc` or `-plugin-opt=-enable-tlsdesc`, with unsupported-target and unsupported-argument diagnostics for AArch64/macOS or wrong spellings like `gnu2` on unsupported targets. Integration role is TLS relocation model policy. Risk: default TLSDESC enablement is highly target-specific and can drift.
