# Research: sources/llvm-project/lldb/test/API/functionalities/unwind/cortex-m-exception/armv7m-nofpu-exception.yaml

## Purpose
This YAML fixture describes target/core-file metadata used by an LLDB unwind test. It is data consumed by the test harness, not executable code.

## Important APIs/Data Structures
- Top-level keys: `cpu`, `threads`, `memory-regions`.
- File length is 87 lines of serialized fixture data.

## Control Flow
- There is no procedural control flow; LLDB test code loads this data to synthesize or describe a target/core state.
- Register, memory, section, UUID, and architecture fields become debugger-visible state during the unwind assertion.

## Dependencies
- Depends on the associated Python test and any conversion helper referenced there to load this serialized fixture.
- Schema stability matters because field names are consumed by LLDB test utilities.

## Integration Points
- Used by the same-directory unwind test to create a reproducible architecture-specific debugging scenario.
- Pairs with sibling binary/core metadata files in the listed subset.

## Risks
- Small address/register changes can invalidate expected frames or symbols.
- Architecture-specific serialized state may only be meaningful when the matching LLVM target support is available.

## Test and Build Signals
- Static fixture; no compilation flags are declared in this file.
- Presence of architecture and memory/register metadata signals that validation happens through debugger load/unwind behavior.
