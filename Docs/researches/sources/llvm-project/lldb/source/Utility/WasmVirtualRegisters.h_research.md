# Research: sources/llvm-project/lldb/source/Utility/WasmVirtualRegisters.h

## Purpose
Defines LLDB's encoding scheme for representing WebAssembly locals, globals, and operand-stack values as virtual register numbers. This fills a gap because LLDB does not have a separate address space for those Wasm locations.

## Important APIs/Data Structures
`WasmVirtualRegisterKinds` defines tags for not-a-Wasm location, local, global, and operand-stack value. Constants define a 2-bit tag mask, 30-bit index mask, and tag shift of 30. Inline helpers are `GetWasmVirtualRegisterTag`, `GetWasmVirtualRegisterIndex`, and `GetWasmRegister`.

## Control Flow
There is no runtime branching beyond bit operations. `GetWasmRegister` packs tag and index into a 32-bit register value; the other helpers unpack those fields.

## Dependencies
Includes `lldb/lldb-private.h` and uses fixed-width integer types.

## Integration Points
Wasm expression, variable, or register-location code can encode nontraditional storage locations into LLDB's register-oriented paths.

## Risks
Indices are truncated to 30 bits and tags to 2 bits. Any consumer must avoid treating these values as real architecture registers without checking the tag. The encoding contract must remain stable for producer/consumer agreement.

## Test/Build Signals
Tests should cover round-trip packing/unpacking for each tag, max 30-bit index, truncation behavior for oversized inputs, and not-a-Wasm-location detection.
