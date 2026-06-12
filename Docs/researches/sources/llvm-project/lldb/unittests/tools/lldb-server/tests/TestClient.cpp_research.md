# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/TestClient.cpp

## Purpose
Implements a test GDB-remote client that launches lldb-server/debugserver, negotiates packets, and parses responses.

## Important APIs/Data Structures
TestClient, GDBRemoteCommunicationClient, ConnectionFileDescriptor, TCPSocket, Host::LaunchProcess, ProcessLaunchInfo, Args, SendPacketAndWaitForResponse, ReadPacket, qProcessInfo, qRegisterInfos, Continue, SetInferior, SetBreakpoint, GetJThreadsInfo.

## Control Flow
launchCustom builds server arguments for reverse-connect mode, opens a local listening TCP socket, launches the server process, accepts the connection, enters no-ack mode, and optionally queries process/register info. Command helpers send packets, parse error packets, and update cached process/register/stop-reply state.

## Dependencies
Depends on TestClient.h, socket utilities, HostInfo, TCPSocket, ConnectionFileDescriptorPosix, Args, LLVM StringExtras/path/error helpers, gtest, and MessageObjects parsers.

## Integration Points
This is the transport bridge used by LLGSTest to drive real server binaries while still asserting through typed test objects.

## Risks
Launch/accept timeouts, reverse-connect networking, server command-line differences, and destructor kill-packet behavior can make failures noisy. qRegisterInfos stops on first parse failure and requires a generic PC register.

## Test/Build Signals
Runtime signals are llvm::Error/Expected success values, packet logs through GTEST_LOG_, cached ProcessInfo/RegisterInfo, and parsed StopReply objects.
