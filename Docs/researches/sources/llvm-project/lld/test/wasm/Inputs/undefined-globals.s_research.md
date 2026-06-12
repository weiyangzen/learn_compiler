# Research: sources/llvm-project/lld/test/wasm/Inputs/undefined-globals.s

## Purpose
This is a focused WebAssembly input fixture for undefined-symbol diagnostics, spelling corrections, and C++/C hints. It defines deliberately small symbols, sections, IR metadata, or YAML records that parent wasm tests assemble, archive, or link.

## Important APIs/Data Structures
- Commands/substitutions: sed.
- Symbols/directives/data keys: .globl use_undef_global, .globl unused_undef_global, .globl used_undef_global, .globaltype unused_undef_global, i64, immutable, .globaltype used_undef_global, i64, immutable, use_undef_global, .functype use_undef_global () -> (i64).

## Control Flow
There is no independent lit pipeline unless RUN lines are present. Parent tests provide control flow by referencing this file through `%p/Inputs`, assembling it, adding it to an archive, or converting YAML to an object.

## Dependencies
- Tooling: sed.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
Parent wasm tests depend on the exact names, visibilities, signatures, COMDAT groups, custom sections, and metadata records in this fixture.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.
- Undefined-symbol tests depend on both linker policy and diagnostic wording/hints.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 12 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `.globl use_undef_global`
  - `.globl unused_undef_global`
  - `.globl used_undef_global`
  - `.globaltype unused_undef_global, i64, immutable`
  - `.globaltype used_undef_global, i64, immutable`
  - `use_undef_global`
  - `.functype use_undef_global () -> (i64)`
- Representative checks:
  - No local FileCheck lines were found.
