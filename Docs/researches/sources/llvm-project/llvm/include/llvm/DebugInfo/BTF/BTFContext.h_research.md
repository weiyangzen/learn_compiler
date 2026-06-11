# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTFContext.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTFContext.h`
Purpose: `DIContext` adapter exposing BTF line info to generic debug-info consumers such as `llvm-objdump`.

Key symbols/config: owns a `BTFParser`, overrides line-info/inlining/local queries, leaves `dump()` intentionally inert for DWARF-style `--dwarf` requests, and provides static `create`. Dependencies/integration: bridges object-file BTF data into LLVM’s debugger-style `DIContext` abstraction. Risks/study notes: only line/local-style queries are meaningful here; the no-op `dump()` documents a feature gap rather than an error.
