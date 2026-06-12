# Research: sources/llvm-project/lldb/test/API/functionalities/dwo/main.dwo.yaml

## Purpose
It describes the split DWARF companion object, including `.debug_str.dwo`, `.debug_str_offsets.dwo`, `.debug_info.dwo`, and `.debug_abbrev.dwo` sections. In the listed subset, it participates in split DWARF coverage where a skeleton object and a .dwo companion both carry a zero DWO ID.

## Important APIs/data structures
Important data structures are YAML `FileHeader`, `Sections`, `Symbols`, relocation records, and DWARF payloads. Extracted entries include `.debug_str.dwo`, `.debug_str_offsets.dwo`, `.debug_info.dwo`, `.debug_abbrev.dwo`, `.strtab`, `FileHeader`, `Sections`. The file is an object-file recipe for `yaml2obj`.

## Control Flow
There is no runtime control flow in the YAML itself. The effective flow is `yaml2obj` materialization, LLDB target creation from the object, relocation/debug-section parsing, and lookup of line/function data from the emitted sections.

## Dependencies
Dependencies are ELF/YAML object semantics and `yaml2obj`; section types observed include `ET_REL`, `SHT_PROGBITS`. Paired listed YAML/object files provide the split-debug relationship.

## Integration Points
Integration point is `self.yaml2obj` in the DWO test, which materializes this YAML into an object/debug companion consumed by `CreateTarget` and breakpoint/function resolution.

## Risks
Primary risks: hex payloads and relocation offsets are brittle and hard to review manually.

## test/build signals
Build signal is successful `yaml2obj` conversion. Test signal is LLDB creating a target, resolving a source breakpoint, and loading enough split DWARF information to resolve function metadata.
