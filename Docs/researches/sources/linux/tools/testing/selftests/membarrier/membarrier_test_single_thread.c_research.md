# Research: sources/linux/tools/testing/selftests/membarrier/membarrier_test_single_thread.c

## Purpose
This program runs the shared membarrier test suite in a single-threaded process. It validates baseline membarrier syscall behavior without pthread interaction.

## Important APIs/Data Structures
The file includes `membarrier_test_impl.h`, which supplies all static test helpers and the `registrations` tracker. The local `main()` only configures kselftest output and call order.

## Control Flow
`main()` prints the kselftest header, sets a plan of 18, checks initial registrations with command `0`, validates query support, runs failure-path tests, runs success/registration tests, checks registrations again with command `0`, and exits pass.

## Dependencies
It depends on the membarrier syscall, kernel UAPI headers, and kselftest helpers. Although pthread headers are included through the shared implementation, this binary does not create threads.

## Integration Points
It is one of two generated membarrier binaries and provides the single-thread baseline for the multi-thread companion.

## Risks
The test plan count must match the number of result emissions from the shared helpers, including optional sync-core behavior. Kernel changes in command availability can affect emitted result count and expectations.

## Test/Build Signals
Pass means all queried and registered commands behave as expected. Skip indicates disabled or insufficient membarrier support. Failure messages come from the shared helper with command, flags, errno, and registration details.
