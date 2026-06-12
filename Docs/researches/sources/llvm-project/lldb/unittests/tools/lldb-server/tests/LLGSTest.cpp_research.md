# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/LLGSTest.cpp

## Purpose
Contains end-to-end lldb-server/debugserver protocol tests using TestClient and helper inferiors.

## Important APIs/Data Structures
TestBase, TestClient::launchCustom, ContinueAll, SendMessage, GetLatestStopReplyAs, StopReplyExit, WaitStatus, LLGS_TEST, DS_TEST.

## Control Flow
Tests launch the selected server in reverse-connect mode with environment_check, continue the process, and validate exit status. Additional LLGS-only tests check vAttach error string behavior and qStructuredDataPlugins response.

## Dependencies
Depends on TestBase.h, lldb/Host/Host.h, LLVM error matchers, gtest, and the environment_check inferior.

## Integration Points
Exercises real remote server startup, packet exchange, environment propagation, attach error reporting, and structured-data plugin queries.

## Risks
Tests are server/platform-sensitive and include a Windows exclusion for a race. DS_TEST and LLGS_TEST macros split behavior between debugserver and lldb-server builds.

## Test/Build Signals
Runtime gtests validate remote connection success, process exit stop replies, expected packet errors, and exact qStructuredDataPlugins output.
