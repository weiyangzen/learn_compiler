# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/TestClient.h

## Purpose
Declares the lldb-server/debugserver test client and server-selection macros.

## Important APIs/Data Structures
LLGS_TEST, DS_TEST, LLDB_SERVER_IS_DEBUGSERVER, TestClient static launch methods, SendMessage overloads/templates, ContinueAll, ContinueThread, GetLatestStopReplyAs, GetPcRegisterId.

## Control Flow
The class derives from GDBRemoteCommunicationClient, owns cached process info, register infos, latest stop reply, and the PC register id. The templated SendMessage sends a packet then invokes P::create on the response.

## Dependencies
Depends on MessageObjects.h, GDBRemoteCommunicationClient, ProcessLaunchInfo, ArchSpec, Connection, LLVM Casting/ErrorExtras/FormatVariadic, memory/optional/string.

## Integration Points
Shared interface between LLGSTest and TestClient.cpp, hiding transport details while exposing typed packet operations.

## Risks
Macros disable tests depending on server flavor, so coverage differs between debugserver and lldb-server builds. GetLatestStopReplyAs relies on LLVM RTTI-style classof behavior.

## Test/Build Signals
Compile-time macro expansion chooses active tests; runtime Expected/Error values communicate packet and parse status.
