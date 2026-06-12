# Research: sources/llvm-project/lld/test/MachO/Inputs/double-unwind-info.yaml

## Purpose
- Supplies a yaml2obj-backed fixture for compact-unwind duplicate/overlap fixture data; the YAML encodes object-file structures that a linked Mach-O regression test needs but does not want to spell in assembly.

## Important APIs/Data Structures
- YAML object keys observed: `FileHeader`, `LoadCommands`, `LinkEditData`.
- `yaml2obj` is the boundary API: the fixture describes Mach-O headers, sections, relocations, unwind records, and symbols for linker ingestion.

## Control Flow
- A lit test invokes `yaml2obj` on this file to materialize a Mach-O object.
- The generated object participates in a link that targets the fixture-specific edge case.
- The caller validates lld output with object inspection tools and FileCheck.

## Dependencies
- No explicit lit feature gate appears in this file.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.
- As an `Inputs` file, it is itself a dependency for neighboring tests rather than a normal top-level lit test.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- Compact-unwind encodings must stay compatible with Apple unwinder expectations and personality/LSDA relocation rules.

## Test/Build Signals
- A passing signal comes from downstream tests that use this fixture and complete their own RUN/FileCheck pipelines.
