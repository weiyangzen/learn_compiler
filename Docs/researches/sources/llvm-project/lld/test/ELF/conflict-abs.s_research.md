# Research: sources/llvm-project/lld/test/ELF/conflict-abs.s

## Purpose
Checks duplicate absolute symbol handling: identical absolute definitions can co-exist, but conflicting absolute values are rejected.

## Important APIs/Data Structures
Defines global absolute symbol `foo = 0x123`, then creates an alternate object with `foo = 0x124`.

## Control Flow
Linking `a.o a.o` as a shared object succeeds and `llvm-readobj --dyn-symbols` checks value `0x123`; linking `a.o b.o` fails and FileCheck validates the duplicate-symbol diagnostic.

## Dependencies
Requires x86, `llvm-mc`, `ld.lld`, `llvm-readobj`, and `FileCheck`.

## Integration Points
Covers lld's symbol resolution for `SHN_ABS` globals and duplicate diagnostics independent of section offsets.

## Risks
Rejecting identical absolute definitions would break common assembler patterns; accepting differing values would make references ambiguous.

## Test/Build Signals
Successful duplicate-identical link publishes `foo` value `0x123`; conflicting values produce exactly one duplicate symbol error.
