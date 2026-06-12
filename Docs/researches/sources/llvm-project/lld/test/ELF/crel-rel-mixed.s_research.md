# Research: sources/llvm-project/lld/test/ELF/crel-rel-mixed.s

## Purpose
Ensures lld rejects relocatable links that would need to convert ARM REL relocations into CREL when inputs mix CREL and normal REL formats.

## Important APIs/Data Structures
Uses `llvm-mc -crel` for `a.o`, normal ARM REL relocations for `b.o`, and `ld.lld -r`.

## Control Flow
Split-file creates two ARM assembly inputs. Linking them relocatably must fail because `b.o:(.rel.text)` cannot be represented in CREL output under the chosen mode.

## Dependencies
Requires ARM support, `split-file`, `llvm-mc`, `ld.lld`, and `FileCheck`.

## Integration Points
Covers lld's compact relocation format handling and mixed relocation-format validation in relocatable output.

## Risks
Silently mixing formats can emit malformed relocation sections or lose relocation semantics during `-r` links.

## Test/Build Signals
The error must read `b.o:(.rel.text): REL cannot be converted to CREL`.
