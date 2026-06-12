# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/inferior/environment_check.cpp

## Purpose
Small inferior executable that verifies LLDB_TEST_MAGIC_VARIABLE is present with the expected value.

## Important APIs/Data Structures
std::getenv, std::string comparison, process exit codes.

## Control Flow
main reads LLDB_TEST_MAGIC_VARIABLE, returns 1 if missing, 2 if it has the wrong value, and 0 when it matches LLDB_TEST_MAGIC_VALUE.

## Dependencies
Depends on cstdlib and string only.

## Integration Points
Used by lldb-server/debugserver unit tests to prove launch environment propagation and --env override behavior.

## Risks
The executable communicates only by exit status, so diagnosis depends on the parent test mapping status codes.

## Test/Build Signals
Runtime exit code 0 is the success signal consumed through StopReplyExit in LLGSTest.
