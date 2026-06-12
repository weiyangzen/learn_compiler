# Research: sources/llvm-project/lldb/test/Shell/Breakpoint/Inputs/single-file-split-dwarf.o.yaml

## Purpose
- Encodes an object-file fixture in yaml2obj format for LLDB breakpoint/debug-info shell tests.
- The file header describes Class=ELFCLASS64, Data=ELFDATA2LSB, Type=ET_REL, Machine=EM_X86_64.

## Important APIs/Data Structures
- Important data sections: .text, .debug_str_offsets, .debug_str, .debug_loc.dwo, .debug_abbrev, .debug_info, .debug_macinfo, .debug_str_offsets.dwo, .debug_str.dwo, .debug_info.dwo, .debug_abbrev.dwo, .debug_addr, .debug_names, .debug_gnu_pubnames, and 3 more.

## Control Flow
- The shell test converts this YAML to an object or executable, then LLDB reads its DWARF/ELF metadata to drive breakpoint or symbol behavior checks.

## Dependencies
- Depends on LLVM yaml2obj/object tooling and LLDB readers for ELF/DWARF sections represented in the YAML.

## Integration Points
- Integrated as an `Inputs` fixture referenced by nearby LLDB Shell tests, keeping complex binary debug-info cases reproducible in source form.

## Risks
- Hex-encoded section payloads are brittle: edits can invalidate offsets, address bases, range-list encodings, or split-DWARF relationships.

## Test and Build Signals
- Successful yaml2obj conversion and LLDB recognition of the encoded debug sections are the key test signals.
