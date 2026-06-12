# Research: sources/llvm-project/lld/test/MachO/Inputs/DependencyDump.py

## Purpose
- Provides a focused Mach-O test helper for dependency-dump style assertions, normalizing dependency information so FileCheck can compare stable output.

## Important APIs/Data Structures
- Python API surface: no explicit class/function declarations found.
- The command-line interface and printed normalized dependency records are the contract consumed by lit tests.

## Control Flow
- Parse command-line inputs from the lit invocation.
- Read the referenced dependency data and emit a deterministic textual form.
- Let the caller validate the normalized output with FileCheck.

## Dependencies
- No explicit lit feature gate appears in this file.
- Requires the lld Mach-O test harness and Darwin-oriented LLVM tools such as `%lld`, `llvm-mc`, `llvm-objdump`, `llvm-otool`, `llvm-nm`, `yaml2obj`, or `llvm-as` as referenced by RUN lines.
- As an `Inputs` file, it is itself a dependency for neighboring tests rather than a normal top-level lit test.

## Integration Points
- Integrates with lld/Mach-O driver and writer behavior: load commands, symbol resolution, stubs/thunks, unwind info, chained fixups, code signing, archives, platform handling, or metadata emission depending on the scenario.
- The checks tie source-level labels and directives to Mach-O sections, bind/rebase streams, symbol tables, load commands, or diagnostics.

## Risks
- The main risk is weakening the lit checks so linker regressions in the intended edge case are no longer observable.

## Test/Build Signals
- A passing signal comes from downstream tests that use this fixture and complete their own RUN/FileCheck pipelines.
