# Research: sources/llvm-project/lldb/include/lldb/API/SBProcessInfoList.h

## Purpose
`SBProcessInfoList` is the public container for process enumeration results. It gives clients indexed access to `SBProcessInfo` records returned by platform queries.

## Important APIs/Data Structures
The API includes construction/copy/assignment, `GetSize`, `GetProcessInfoAtIndex`, and `Clear`. It owns a `std::unique_ptr<lldb_private::ProcessInfoList>` and can be privately constructed from that list.

## Control Flow
`SBPlatform::GetAllProcesses` fills a list. Clients iterate by index, passing an output `SBProcessInfo` reference that reports success through the boolean return value.

## Dependencies
Includes `SBDefines.h` and `<memory>`; forward-declares `ProcessInfoList`.

## Integration Points
The `friend SBPlatform` declaration identifies remote/host platform process discovery as the main producer.

## Risks
The list is a snapshot and can become stale immediately. Indexing requires checking the return value, not just the requested index.

## Test/Build Signals
Tests should cover empty and populated platform listings, copy behavior, clear behavior, invalid index return values, and preservation of process info fields after list copies.
