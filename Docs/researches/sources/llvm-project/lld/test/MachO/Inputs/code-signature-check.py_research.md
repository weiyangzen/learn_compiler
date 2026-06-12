# Research: sources/llvm-project/lld/test/MachO/Inputs/code-signature-check.py

## Purpose
- Validates Mach-O ad hoc code signatures for lit tests by parsing CodeDirectory structures and checking that stored page hashes match the linked binary bytes.

## Important APIs/Data Structures
- Python API surface: `CodeDirectoryVersion`, `CodeDirectory`, `CodeDirectoryBase`, `CodeDirectoryV20100`, `CodeDirectoryV20200`, `CodeDirectoryV20300`, `CodeDirectoryV20400`, `CodeDirectoryBlobIndex`, `CodeDirectorySuperBlob`, `unpack_null_terminated_string`, `main`.
- Code-signing structures are modeled as versioned `NamedTuple` records unpacked with big-endian `struct` formats; `CodeDirectory.make()` selects the record shape from the on-disk version.

## Control Flow
- Parse the binary path and expected code-signature/code-range offsets from argv.
- Read the binary, slice the signature blob, decode the embedded CodeDirectory, and compute SHA-family hashes over the requested code pages.
- Compare computed hashes with the CodeDirectory hash slots and exit nonzero if structure fields or hashes do not match.

## Dependencies
- No explicit lit feature gate appears in this file.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.
- As an `Inputs` file, it is itself a dependency for neighboring tests rather than a normal top-level lit test.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Code-signature parsing is offset- and endian-sensitive; validating the wrong byte range can produce false confidence.

## Test/Build Signals
- A passing signal comes from downstream tests that use this fixture and complete their own RUN/FileCheck pipelines.
