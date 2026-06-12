# Research: sources/llvm-project/lld/test/wasm/Inputs/globals.yaml

## Purpose
This is a focused WebAssembly input fixture for WebAssembly global metadata. It defines deliberately small symbols, sections, IR metadata, or YAML records that parent wasm tests assemble, archive, or link.

## Important APIs/Data Structures
- Commands/substitutions: cat, sed.
- Symbols/directives/data keys: FileHeader, Sections, Signatures, ParamTypes, ReturnTypes, Globals, InitExpr, Functions, Locals, Relocations, SymbolTable, Name: linking, Name: unused_global, Name: used_global, ... .

## Control Flow
There is no independent lit pipeline unless RUN lines are present. Parent tests provide control flow by referencing this file through `%p/Inputs`, assembling it, adding it to an archive, or converting YAML to an object.

## Dependencies
- Tooling: cat, sed.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.
- YAML object records are consumed by `yaml2obj` or produced/checked with `obj2yaml`.

## Integration Points
Parent wasm tests depend on the exact names, visibilities, signatures, COMDAT groups, custom sections, and metadata records in this fixture.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 56 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `FileHeader`
  - `Sections`
  - `Signatures`
  - `ParamTypes`
  - `ReturnTypes`
  - `Globals`
  - `InitExpr`
  - `Functions`
  - `Locals`
  - `Relocations`
- Representative checks:
  - No local FileCheck lines were found.
