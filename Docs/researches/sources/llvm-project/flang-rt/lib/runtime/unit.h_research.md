# Research: sources/llvm-project/flang-rt/lib/runtime/unit.h

## Purpose
Declares the core external Fortran I/O unit abstraction used by the flang runtime. It models numbered external units, predefined stdin/stdout/stderr-style units, file-backed or pseudo-file-backed storage, record positioning, child I/O, and active I/O statement state.

## Important APIs/data structures
Key declarations are `ExternalFileUnit`, `ChildIo`, `FseekWhence`, predefined `defaultInput`, `defaultOutput`, and `errorOutput`, plus the conditional `PseudoOpenFile`. `ExternalFileUnit` inherits connection state, the selected open-file implementation, and `FileFrameClass`; it owns a lock, unit number, direction, record/frame offsets, endianness flags, asynchronous ID bitsets, a variant of active I/O statement states, and a child-I/O stack.

## Control flow
Lookup and creation methods route unit numbers or paths to `ExternalFileUnit` instances. `BeginIoStatement` takes the unit lock, constructs a statement state inside the variant, resets direct-access tracking, and exposes it through `IoStatementState`; `EndIoStatement` releases the active state. Read/write operations pass through framing, record advance/backspace, positioning, direct-record checks, and terminal flush decisions.

## Dependencies
Depends on runtime buffer, connection, environment, file, format, error, statement, lock, memory, and terminator headers, plus common optional, bitset, and variant utilities.

## Integration points
This header is the contract between public I/O entry points and lower-level file/frame code. It also supports offload builds through `RT_API_ATTRS`, `RT_OFFLOAD_*` groups, and `RT_USE_PSEUDO_FILE_UNIT`.

## Risks
Recursive I/O, lock lifetime, record/frame offset accounting, asynchronous ID reuse, and pseudo-file behavior are high-risk areas. The active-state variant must stay aligned with all supported I/O statement classes.

## Test/build signals
I/O behavior is exercised by runtime tests such as external I/O, format, buffer, and input-extension tests. Build coverage depends on both host and offload configurations because pseudo-file and annotation paths are conditional.
