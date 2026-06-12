# Research: sources/llvm-project/lld/test/ELF/comdat-local-signature.s

## Purpose
Checks that COMDAT group deduplication is keyed by the signature symbol name, not by whether that signature symbol is local or global. It also documents that non-`GRP_COMDAT` groups are not deduplicated.

## Important APIs/Data Structures
Defines two grouped sections with `.section ... "aG"`: `.zero` without the COMDAT flag and `.comdat` with `,comdat`. Local symbols `zero` and `comdat` act as group signatures and section contents distinguish duplicated versus retained input.

## Control Flow
The same object is linked twice into one executable. `llvm-readelf -s -x` inspects symbol table entries and hex dumps: `.zero` must contain two bytes from both copies, while `.comdat` must contain a single byte from the prevailing group.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readelf`, and `FileCheck`; it is self-contained and uses no external input file.

## Integration Points
Exercises lld's input section group signature lookup, local-symbol handling, and output section content concatenation for grouped sections.

## Risks
Treating local and global signatures differently would duplicate COMDAT payloads or incorrectly drop non-COMDAT groups. Symbol-table ordering assumptions are also part of the checked surface.

## Test/Build Signals
The build passes when `.zero` dumps `0202`, `.comdat` dumps `01`, and symbol rows show the expected local `zero`/`comdat` definitions.
