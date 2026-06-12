# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/tests/TestBase.cpp

## Purpose
Implements common LLDB server test fixture helpers for log-file naming.

## Important APIs/Data Structures
TestBase::getLogFileName, testing::UnitTest::current_test_info, getenv, llvm::sys::fs::is_directory, llvm::sys::path::append, GTEST_LOG_.

## Control Flow
The helper reads LOG_FILE_DIRECTORY, returns empty when unset or inaccessible, and otherwise builds a server-<testcase>-<test>.log path in that directory.

## Dependencies
Depends on TestBase.h, cstdlib, LLVM filesystem/path utilities, and gtest logging.

## Integration Points
Used by LLGSTest to pass per-test log paths into TestClient::launchCustom.

## Risks
If LOG_FILE_DIRECTORY is invalid, tests silently run without server logs except for a warning, reducing diagnostic detail.

## Test/Build Signals
No standalone runtime assertions; behavior is indirectly visible through server log creation when the environment variable is set.
