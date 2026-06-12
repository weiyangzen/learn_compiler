# Research: sources/llvm-project/lld/test/wasm/Inputs/disallow-feature-foo.yaml

## Purpose
This is a focused WebAssembly input fixture for WebAssembly target-feature metadata. It defines deliberately small symbols, sections, IR metadata, or YAML records that parent wasm tests assemble, archive, or link.

## Important APIs/Data Structures
- Symbols/directives/data keys: FileHeader, Sections, Features, Name: linking, Name: target_features, Name: "foo".

## Control Flow
There is no independent lit pipeline unless RUN lines are present. Parent tests provide control flow by referencing this file through `%p/Inputs`, assembling it, adding it to an archive, or converting YAML to an object.

## Dependencies
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.
- YAML object records are consumed by `yaml2obj` or produced/checked with `obj2yaml`.

## Integration Points
Parent wasm tests depend on the exact names, visibilities, signatures, COMDAT groups, custom sections, and metadata records in this fixture.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.

## Local Evidence
- File length: 14 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `FileHeader`
  - `Sections`
  - `Features`
  - `Name: linking`
  - `Name: target_features`
  - `Name: "foo"`
- Representative checks:
  - No local FileCheck lines were found.
