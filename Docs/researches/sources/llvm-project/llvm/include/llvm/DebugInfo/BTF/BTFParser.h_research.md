# Research: sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTFParser.h

Source group: `group-006183-59c462cabfdc`
Grouped report: `Docs/researches/groups/group-006183-59c462cabfdc_research.md`

## `sources/llvm-project/llvm/include/llvm/DebugInfo/BTF/BTFParser.h`
Purpose: parser and query engine for `.BTF` and `.BTF.ext`.

Key symbols/config: stores string table, native-endian copied type buffer, per-section sorted line/reloc vectors, and `Types` indexed by BTF type ID; exposes lookup/query methods and selective `ParseOptions`. Dependencies/integration: used by `BTFContext` and any consumer needing BTF symbolization or relocation display. Risks/study notes: parser guarantees incomplete-but-not-invalid state on error, so downstream queries may legitimately return partial answers after a failed parse.
