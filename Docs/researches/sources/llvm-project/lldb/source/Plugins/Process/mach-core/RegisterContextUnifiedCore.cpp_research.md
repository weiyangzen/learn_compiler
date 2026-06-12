# Research: sources/llvm-project/lldb/source/Plugins/Process/mach-core/RegisterContextUnifiedCore.cpp

## Purpose
Implements a read-only register context that merges Mach-O `LC_THREAD` register data with optional core-file metadata register definitions/values into one LLDB `RegisterContext`.

## Important APIs/data structures
- `RegisterContextUnifiedCore` stores combined `RegisterSet` entries, combined `RegisterInfo` entries, per-set register-number vectors, and raw register bytes in `m_register_data`.
- Constructor inputs are the thread, concrete frame index, the object-file thread register context, and metadata thread-registers structured data.
- Metadata is expected under a dictionary with `register_info`, `sets`, and `registers` keys.
- `DynamicRegisterInfo::Create` converts metadata register JSON into LLDB register descriptions.

## Control flow
The constructor validates metadata, computes a combined register-data buffer size, copies readable non-value-register bytes from the core `LC_THREAD` context, appends metadata register values at new offsets, builds dynamic register info for metadata, merges register sets by name, and assembles the final register-info list. `ReadRegister` reads 2-, 4-, or 8-byte values from the combined buffer using process byte order. `WriteRegister` always fails because core registers are immutable.

## Dependencies
Depends on LLDB `RegisterContext`, `DynamicRegisterInfo`, `DataExtractor`, `RegisterValue`, `StructuredData`, process byte order/address size, and constant string interning for register-set names.

## Integration points
`ThreadMachCore` constructs this context for frame zero after obtaining an object-file thread context and optional per-thread metadata from the core object file. The resulting context is used by unwinding, stop-info calculation, and user register inspection.

## Risks
Only 2-, 4-, and 8-byte reads are supported; larger vector values may be present in register metadata but cannot be read through this implementation path. Metadata register values are parsed as integers and only handled for selected byte sizes. Register-set name lifetime is handled by `ConstString`; bypassing that pattern would risk dangling pointers. Offset preservation from the core context is deliberate and must not be casually compacted.

## Test/build signals
Built by the Mach core plugin. Tests should cover core files with plain `LC_THREAD` registers, metadata-added registers, duplicate and new register sets, read-only behavior, and register reads used by ARM64 crash stop-info detection.
