# Research: sources/llvm-project/lld/test/wasm/Inputs/signature-mismatch-debug-info-b.s

## Purpose
This is a focused WebAssembly input fixture for WebAssembly signature mismatch behavior. It defines deliberately small symbols, sections, IR metadata, or YAML records that parent wasm tests assemble, archive, or link.

## Important APIs/Data Structures
- Symbols/directives/data keys: .functype foo (i32, i32) -> (), .functype test1 () -> (), .section .text.foo,"",@, .type foo,@function, foo, .section .text.test1,"",@, .globl test1, .type test1,@function, test1, .section .debug_info,"",@, .int32 foo, .int32 test1.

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
- File length: 24 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `.functype foo (i32, i32) -> ()`
  - `.functype test1 () -> ()`
  - `.section .text.foo,"",@`
  - `.type foo,@function`
  - `foo`
  - `.section .text.test1,"",@`
  - `.globl test1`
  - `.type test1,@function`
  - `test1`
  - `.section .debug_info,"",@`
- Representative checks:
  - No local FileCheck lines were found.
