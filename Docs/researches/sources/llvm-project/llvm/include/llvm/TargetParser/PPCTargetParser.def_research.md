# Research: sources/llvm-project/llvm/include/llvm/TargetParser/PPCTargetParser.def

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/PPCTargetParser.def`
Purpose/role: central macro database for PPC CPU spellings, Linux/AIX feature-detection metadata, and AIX `_system_configuration` layout details. Important symbols/configuration: `PPC_CPU` entries encode per-OS support methods (`BUILTIN_PPC_TRUE`, `USE_SYS_CONF`, `SYS_CALL`, etc.), `PPC_LNX_FEATURE` and `PPC_AIX_FEATURE` map feature names to hwcap/sysconf probing rules, and `PPC_SYSTEMCONFIG_TYPE` captures the IR-visible structure layout for `_system_configuration`. Dependencies/integration: intended for repeated inclusion by target parser and builtin-support code; it ties frontend builtins like `__builtin_cpu_is/supports` to OS-specific runtime detection. Risks/study notes: this file is highly ABI-sensitive because offsets, syscall IDs, and structure layouts must match libc/kernel/AIX headers; macro undef/redef control is complex and misuse can leave stale definitions in includers.
