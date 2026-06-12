# Research: sources/llvm-project/lld/test/wasm/bsymbolic.s

## Purpose
This WebAssembly lit test covers WebAssembly `-Bsymbolic` behavior. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: wasm-ld, llvm-mc, obj2yaml, FileCheck, env.
- Symbols/directives/data keys: .globl foo, foo, .functype foo () -> (), .globl get_foo_address, get_foo_address, .functype get_foo_address () -> (i32), .globl get_bar_address, get_bar_address, .functype get_bar_address () -> (i32), .globl bar, .section .data.bar,"",@, bar, .size bar, 4.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: No local RUN directives; this file is consumed as a fixture/configuration artifact.

## Dependencies
- Tooling: wasm-ld, llvm-mc, obj2yaml, FileCheck, env.
- WebAssembly object/link semantics, wasm32/wasm64 triples, and wasm YAML schemas are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- As a fixture, small symbol/section/signature edits can break parent tests that rely on exact names and metadata.

## Test/Build Signals
- Validated indirectly by parent lit tests that consume this fixture.
- No local FileCheck lines were found; pass/fail evidence comes from parent tests or script execution.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 125 lines.
- Command summary: No local RUN directives; this file is consumed as a fixture/configuration artifact.
- Representative symbols/data:
  - `.globl foo`
  - `foo`
  - `.functype foo () -> ()`
  - `.globl get_foo_address`
  - `get_foo_address`
  - `.functype get_foo_address () -> (i32)`
  - `.globl get_bar_address`
  - `get_bar_address`
  - `.functype get_bar_address () -> (i32)`
  - `.globl bar`
- Representative checks:
  - No local FileCheck lines were found.
