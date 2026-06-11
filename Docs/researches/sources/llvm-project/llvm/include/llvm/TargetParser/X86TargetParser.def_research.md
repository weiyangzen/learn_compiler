# Research: sources/llvm-project/llvm/include/llvm/TargetParser/X86TargetParser.def

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/X86TargetParser.def`
Purpose/role: X-macro source for x86 vendor names, CPU type/subtype spellings, and feature names/priorities used by builtins and target multiversioning. Important symbols/configuration: `X86_VENDOR`, `X86_CPU_TYPE`, `X86_CPU_SUBTYPE`, `X86_FEATURE_COMPAT`, `X86_FEATURE`, and `X86_MICROARCH_LEVEL`; comments stress that ordering and ABI values must match compiler-rt/libgcc for `__builtin_cpu_is` and `__builtin_cpu_supports`. Dependencies/integration: consumed by `X86TargetParser.h` and frontend/builtin code; the `ABI_VALUE` field is specifically tied to support-mask layout. Risks/study notes: this is ABI-critical shared vocabulary, so even alias additions can affect builtin compatibility; `MAX_PRIORITY` must track the highest multiversioning priority.
