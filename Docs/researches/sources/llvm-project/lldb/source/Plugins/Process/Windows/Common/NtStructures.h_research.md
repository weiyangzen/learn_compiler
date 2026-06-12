# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/NtStructures.h

## Purpose
`NtStructures.h` defines a local `TEB64` layout fragment used when Windows SDK headers do not provide the needed 64-bit Thread Environment Block shape.

## Important APIs/data structures
- `struct TEB64` models reserved fields up to `TlsSlots[64]` and `TlsExpansionSlots`.
- The comments state the layout is adapted from the 32-bit TEB in `winternl.h` and is currently concerned with TLS slot positions.

## Control flow
There is no executable control flow. Consumers include the structure to calculate or read TEB fields consistently for 64-bit processes.

## Dependencies
The header includes `lldb/Host/windows/windows.h` for Windows scalar types such as `ULONG64` and `BYTE`.

## Integration points
This structure is a support type for Windows process code that needs TEB/TLS layout knowledge. In the listed files it is standalone, but it belongs to the same common Windows process plugin area.

## Risks
TEB layout is undocumented and may vary by Windows version or architecture. The struct contains large reserved regions; if offsets drift, TLS reads can become wrong without a compile-time failure.

## Test/build signals
Build coverage only confirms type availability. Runtime validation requires tests or diagnostics that read TLS slots from known Windows threads, especially on 64-bit Windows versions supported by LLDB.
