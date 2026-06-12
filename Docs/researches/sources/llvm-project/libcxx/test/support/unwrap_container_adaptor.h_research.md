# Research: sources/llvm-project/libcxx/test/support/unwrap_container_adaptor.h

## Purpose
Exposes underlying containers from standard container adaptors for tests.

## Important APIs/Data Structures
unwrap_container_adaptor(ContainerAdaptor&) returning adaptor.*&ContainerAdaptor::c.

## Control Flow
The helper uses a pointer-to-member to access the protected container member c through the adaptor type in test code.

## Dependencies
Depends on the standard adaptor convention that the underlying container member is named c and is accessible through the expression used here.

## Integration Points
Used by tests for queue, priority_queue, and stack when assertions require direct inspection of the backing container.

## Risks
This relies on implementation-permitted testing access to a protected member name and may fail if an adaptor does not expose c with the expected spelling.

## Test/Build Signals
Build signal is successful member pointer formation for the adaptor under test; runtime signal is direct container assertions.
