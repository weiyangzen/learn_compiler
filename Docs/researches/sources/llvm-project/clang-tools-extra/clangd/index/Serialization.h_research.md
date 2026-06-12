# Research: sources/llvm-project/clang-tools-extra/clangd/index/Serialization.h

## Purpose
Declares clangd index-file serialization APIs. It describes production RIFF format and debug YAML format for symbols, references, relations, include graphs, and compile command metadata.

## Important APIs/data structures
`IndexFileFormat` selects RIFF or YAML. `IndexFileIn` owns optional slabs and metadata read from disk. `IndexFileOut` references slabs and metadata to be written and can be constructed from `IndexFileIn`. Public functions include `readIndexFile()`, stream insertion for `IndexFileOut`, `toYAML()` overloads, and `loadIndex()`.

## Control flow
Readers parse raw file contents into optional data sections. Writers stream an `IndexFileOut` in the selected format. `loadIndex()` reads from a filename and immediately builds a static query index.

## Dependencies
Depends on include graph definitions, index and symbol types, Clang compile commands, and LLVM error handling.

## Integration points
Used by static/background index storage, sharding, debugging output, and standard index loading for clangd.

## Risks
`IndexFileOut` stores raw pointers to input data, so referenced slabs/graphs/commands must outlive streaming. YAML is documented as debug/experimental, not production.

## Test/build signals
Tests should validate optional section handling, pointer construction from `IndexFileIn`, YAML conversions for debug representations, and load behavior with invalid files.
