# Research: sources/llvm-project/lldb/unittests/tools/lldb-server/inferior/thread_inferior.cpp

## Purpose
Helper inferior that creates a controllable multithreaded process for lldb-server tests.

## Important APIs/Data Structures
std::thread, std::atomic, std::chrono sleeps, argv parsing, vector of threads.

## Control Flow
The program parses command-line arguments, starts worker threads, keeps them alive through atomic state, and exits after the configured behavior completes. It is intended to give remote-server tests a predictable threaded inferior.

## Dependencies
Depends on C++ threading, atomics, chrono, string, and vector.

## Integration Points
Built by the lldb-server unittest CMake file and referenced via LLDB_TEST_INFERIOR_PATH for tests that need thread enumeration or stop-reply data.

## Risks
Thread scheduling can introduce timing sensitivity. Because the helper is generic, parent tests must coordinate lifecycle carefully to avoid hangs.

## Test/Build Signals
Build success creates the helper; runtime signals are process/thread states observed by lldb-server tests.
