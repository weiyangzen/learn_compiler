# Research: sources/llvm-project/lld/test/wasm/Inputs/locals-duplicate2.ll

## Purpose
This is a focused WebAssembly input fixture for WebAssembly input fixture behavior. It defines deliberately small symbols, sections, IR metadata, or YAML records that parent wasm tests assemble, archive, or link.

## Important APIs/Data Structures
- Symbols/directives/data keys: entry, @colliding_func1, @colliding_func2, @colliding_func3, @get_global1B, @get_global2B, @get_global3B, @get_func1B, @get_func2B, @get_func3B, @colliding_global1, @colliding_global2, @colliding_global3, target triple.

## Control Flow
There is no independent lit pipeline unless RUN lines are present. Parent tests provide control flow by referencing this file through `%p/Inputs`, assembling it, adding it to an archive, or converting YAML to an object.

## Dependencies
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.
- LLVM IR syntax and module metadata are materialized by `llvm-as` or `opt` where used.

## Integration Points
Parent wasm tests depend on the exact names, visibilities, signatures, COMDAT groups, custom sections, and metadata records in this fixture.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.

## Local Evidence
- File length: 52 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `entry`
  - `@colliding_func1`
  - `@colliding_func2`
  - `@colliding_func3`
  - `@get_global1B`
  - `@get_global2B`
  - `@get_global3B`
  - `@get_func1B`
  - `@get_func2B`
  - `@get_func3B`
- Representative checks:
  - No local FileCheck lines were found.
