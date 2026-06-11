# Research: sources/llvm-project/llvm/lib/MC/MCDXContainerWriter.cpp

Source group: `group-006356-7faeb641402f`
Grouped report: `Docs/researches/groups/group-006356-7faeb641402f_research.md`

## `sources/llvm-project/llvm/lib/MC/MCDXContainerWriter.cpp`
- Purpose: writes DXContainer binaries from assembled sections. It computes part offsets/sizes, emits the DXBC header, per-part headers, optional DXIL program header, section payloads, and 4-byte padding.
- Dependencies/integration: consumes `MCAssembler` section sizes/data and `MCContext` target triple info to derive shader kind, OS-version-based program version, and DXIL version fields. Section names are treated as 4-byte part identifiers.
- Risks/study notes: multiple 32-bit size assertions guard format limits; DXIL is special-cased twice (offset computation and header emission). The function currently returns `0` despite writing output, so callers likely ignore the return value or interpret it differently than other object writers.
