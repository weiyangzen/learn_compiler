# Research: sources/gcc/libitm/testsuite/libitm.c/txrelease.c

## Purpose
Exercises thread-exit cleanup paths for per-thread transaction state.

## Important APIs/Data Structures
Uses a pthread TLS key with destructor `thread_exit_handler`, shared counter `round`, and transactions executed both in the thread body and from the destructor.

## Control Flow
The worker creates a TLS key, stores thread-specific data, runs one transaction, and exits. The destructor runs, verifies progress, starts another transaction, and stores TLS data again. `main` joins and expects `round == 2`.

## Dependencies
Depends on pthread TLS destructors and libitm releasing or reinitializing thread-local transaction data cleanly at thread teardown.

## Integration Points
Targets gtm-thread lifecycle handling rather than any specific STM backend.

## Risks
The test comments admit it cannot directly prove memory release, only that repeated destructor-triggered reuse does not fail.

## Test/Build Signals
Important signal for TLS cleanup robustness under thread exit.
