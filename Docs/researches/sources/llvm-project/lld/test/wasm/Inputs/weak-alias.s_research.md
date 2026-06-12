# Research: sources/llvm-project/lld/test/wasm/Inputs/weak-alias.s

## Purpose
This is a focused WebAssembly input fixture for weak definitions, weak references, weak imports, aliases, binding, and visibility. It defines deliberately small symbols, sections, IR metadata, or YAML records that parent wasm tests assemble, archive, or link.

## Important APIs/Data Structures
- Symbols/directives/data keys: .globl direct_fn, direct_fn, .functype direct_fn () -> (i32), .globl call_direct, call_direct, .functype call_direct () -> (i32), .functype alias_fn () -> (i32), .globl call_alias, call_alias, .functype call_alias () -> (i32), .globl call_alias_ptr, call_alias_ptr, .functype call_alias_ptr () -> (i32), .globl call_direct_ptr, ... .

## Control Flow
There is no independent lit pipeline unless RUN lines are present. Parent tests provide control flow by referencing this file through `%p/Inputs`, assembling it, adding it to an archive, or converting YAML to an object.

## Dependencies
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
Parent wasm tests depend on the exact names, visibilities, signatures, COMDAT groups, custom sections, and metadata records in this fixture.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.
- Weak behavior combines symbol strength, lazy extraction, visibility, and import/export binding, so regressions may be subtle.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.

## Local Evidence
- File length: 36 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `.globl direct_fn`
  - `direct_fn`
  - `.functype direct_fn () -> (i32)`
  - `.globl call_direct`
  - `call_direct`
  - `.functype call_direct () -> (i32)`
  - `.functype alias_fn () -> (i32)`
  - `.globl call_alias`
  - `call_alias`
  - `.functype call_alias () -> (i32)`
- Representative checks:
  - No local FileCheck lines were found.
