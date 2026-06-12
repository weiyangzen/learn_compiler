# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/qOffsets.yaml

## Purpose
Defines a small AArch64 ELF with a GNU ABI note for qOffsets relocation testing.

## Important APIs and Data Structures
ELF64 AArch64 header, `.text`, and `.note.ABI-tag` sections.

## Control Flow
LLDB loads it under a remote-linux platform and applies offsets reported by the mock responder.
Before connection, the `.text` load address is invalid; after connection, the qOffsets response supplies the relocation base that makes the section address meaningful.

## Dependencies
Used by `TestqOffsets.py`.

## Integration Points
Links qOffsets packet semantics to section load-address adjustment.
The dependent test checks that the remote protocol offset is applied to the object section rather than accidentally using a local host binary or stale load address.

## Risks
Changing base section addresses changes the expected relocation math.

## Test and Build Signals
The signal is indirect: dependent LLDB API tests should be able to materialize the fixture and observe the expected module, section, symbol, or debug-info behavior.
