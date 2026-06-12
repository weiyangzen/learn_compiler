# Research: sources/llvm-project/lld/test/wasm/Inputs/call-indirect.s

## Purpose
This is a focused WebAssembly input fixture for WebAssembly indirect-call/type relocation behavior. It defines deliberately small symbols, sections, IR metadata, or YAML records that parent wasm tests assemble, archive, or link.

## Important APIs/Data Structures
- Symbols/directives/data keys: .globl bar, bar, .functype bar () -> (i64), .globl call_bar_indirect, call_bar_indirect, .functype call_bar_indirect () -> (), .section .data.indirect_bar,"",@, indirect_bar, .int32 bar, .size indirect_bar, 4, .section .data.indirect_foo,"",@, indirect_foo, .int32 foo, .size indirect_foo, 4, ... .

## Control Flow
There is no independent lit pipeline unless RUN lines are present. Parent tests provide control flow by referencing this file through `%p/Inputs`, assembling it, adding it to an archive, or converting YAML to an object.

## Dependencies
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
Parent wasm tests depend on the exact names, visibilities, signatures, COMDAT groups, custom sections, and metadata records in this fixture.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.

## Local Evidence
- File length: 31 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `.globl bar`
  - `bar`
  - `.functype bar () -> (i64)`
  - `.globl call_bar_indirect`
  - `call_bar_indirect`
  - `.functype call_bar_indirect () -> ()`
  - `.section .data.indirect_bar,"",@`
  - `indirect_bar`
  - `.int32 bar`
  - `.size indirect_bar, 4`
- Representative checks:
  - No local FileCheck lines were found.
