# Research: sources/llvm-project/llvm/include/llvm/TargetParser/XtensaTargetParser.def

Source group: `group-006242-48da60754e7d`
Grouped report: `Docs/researches/groups/group-006242-48da60754e7d_research.md`

## `sources/llvm-project/llvm/include/llvm/TargetParser/XtensaTargetParser.def`
Purpose/role: X-macro database for Xtensa feature names and named CPU presets. Important symbols/configuration: `XTENSA_FEATURE` enumerates ISA capability strings, and `XTENSA_CPU` maps CPUs such as `ESP8266` and `ESP32` to large `XF_*` bitmask bundles. Dependencies/integration: included by `XtensaTargetParser.h` to generate enums and CPU tables. Risks/study notes: CPU feature sets are hand-assembled long expressions, making omission/regression risk high; the file defines but immediately undefines `XTENSA_CPU_ALIAS` without entries, suggesting alias support exists structurally but is unused here.
