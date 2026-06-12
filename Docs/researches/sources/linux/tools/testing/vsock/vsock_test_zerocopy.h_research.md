# Research: sources/linux/tools/testing/vsock/vsock_test_zerocopy.h

## Purpose
This header declares the zerocopy test callbacks that are implemented in `vsock_test_zerocopy.c` and registered from `vsock_test.c`.

## Important APIs/Data Structures
It includes `util.h` for `struct test_opts` and declares stream, seqpacket, empty-error-queue, and mangle test client/server callback pairs.

## Control Flow
There is no runtime control flow. The header establishes that each declared function follows the `void (*)(const struct test_opts *)` test-runner callback signature.

## Dependencies
The declarations require `struct test_opts` from the shared utility header and the implementation object at link time.

## Integration Points
`vsock_test.c` includes this header to populate its `test_cases[]` array with zerocopy scenarios while keeping the larger zerocopy data tables in a separate file.

## Risks
The header must stay synchronized with the implementation and the test-case registrations. Removing or renaming a callback breaks `vsock_test` link or compile.

## Test/Build Signals
Build success of `vsock_test` confirms the declarations match implementation. Runtime signals are the individual zerocopy test cases passing in the main suite.
