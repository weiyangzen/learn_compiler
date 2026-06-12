# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/TestBase.h

## Purpose
Defines common gtest fixtures and path helpers for lldb-server/debugserver unit tests.

## Important APIs/Data Structures
TestBase, StandardStartupTest, getLogFileName, getInferiorPath, FileSystem::Initialize/Terminate, HostInfo::Initialize/Terminate, GetLocalhostIP, TestClient.

## Control Flow
The fixture initializes host filesystem/info support, offers log-file and inferior executable path construction, and provides a StandardStartupTest derivative for tests that need a launched client setup.

## Dependencies
Depends on TestClient.h, TestingSupport socket utilities, LLDB FileSystem/HostInfo/Socket, LLVM path support, LLVM error matchers, and gtest.

## Integration Points
Centralizes setup shared by LLDBServerTests and ties CMake-provided LLDB_TEST_INFERIOR_PATH/SUFFIX definitions to runtime executable lookup.

## Risks
Global HostInfo/FileSystem initialization must match test lifecycle. Inferior path construction depends on compile definitions from the parent CMake file.

## Test/Build Signals
Fixture setup/teardown success and derived-test launch behavior are the primary runtime signals.
