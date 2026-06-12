# Research: sources/llvm-project/lldb/tools/yaml2macho-core/LCNoteWriter.h

## Purpose
Declares LC_NOTE writer functions for binary-load and addressable-bits metadata.

## Important APIs/data structures
The public APIs are `create_lc_note_binary_load_cmd` and `create_lc_note_addressable_bits`, both taking a `CoreSpec`, a load-command byte vector, metadata input, a payload byte vector, and a file offset.

## Control flow
The header only declares serialization entry points. Callers provide mutable vectors that the implementation appends to.

## Dependencies
Depends on `CoreSpec.h`, `<stdio.h>` for `off_t` visibility in this environment, and `<vector>`.

## Integration points
Integrated by `yaml2macho.cpp`, which calls these functions first for command-size discovery and then for final command/payload generation.

## Risks
The API exposes raw byte-vector mutation and trusts callers to pass the matching payload file offset. There is no error-return channel.

## Test/build signals
Build signal is successful declaration use by `yaml2macho.cpp`; runtime validation is through generated LC_NOTE records.
