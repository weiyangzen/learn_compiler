# Research: sources/llvm-project/lldb/unittests/DAP/DAPSessionManagerTest.cpp

## Purpose
This test suite validates singleton behavior and lifecycle operations for `lldb_dap::DAPSessionManager`. It ensures sessions can be registered, enumerated, disconnected, unregistered, and waited on from the DAP test harness.

## Important APIs/data structures
The file uses `DAPSessionManager::GetInstance`, `RegisterSession`, `UnregisterSession`, `GetActiveSessions`, `DisconnectAllSessions`, and `WaitForAllSessionsToDisconnect`. The fixture derives from `DAPTestBase`, which supplies `dap` and `loop`.

## Control flow
The tests compare singleton addresses, register the fixture session, inspect active-session vectors with `std::count`, and unregister through a separate thread because `UnregisterSession` uses `std::notify_all_at_thread_exit`. One test calls `DisconnectAllSessions` and confirms it requests shutdown without immediately removing the session. Another delays unregistering for 100 ms and verifies `WaitForAllSessionsToDisconnect` blocks until the session disappears.

## Dependencies
The suite depends on `DAPSessionManager.h`, `TestBase.h`, LLDB `SBDebugger`, threading primitives, gtest, and gmock.

## Integration points
The manager coordinates global DAP shutdown and active session tracking. It integrates with `MainLoop` ownership and `DAP` instances created by `DAPTestBase`.

## Risks
The singleton is global across tests, so leaks or failed unregisters can affect later tests. Time-based waiting can be sensitive to slow or overloaded builders. The tests cover one session, not multiple independent loops.

## Test/build signals
Passing tests signal correct session registration state and blocking semantics. Failures can indicate synchronization regressions, stale global session state, or changed disconnect behavior.
