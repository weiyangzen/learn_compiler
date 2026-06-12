# Research: sources/llvm-project/libsycl/src/exception_list.cpp

## Purpose
This file implements minimal `sycl::exception_list` accessors.

## Important APIs/Data Structures
The methods are `exception_list::size`, `begin`, and `end`, all forwarding to internal `MList`.

## Control Flow
There is no mutation or filtering logic here. Consumers can inspect the list size and iterate stored exception pointers/objects according to the header-defined iterator type.

## Dependencies
The file includes libsycl config and the exception header.

## Integration Points
Queue asynchronous exception handling is expected to pass `exception_list` values to user async handlers. In this subset, `QueueImpl` stores an async handler but does not visibly use `exception_list`.

## Risks
The implementation is simple, but broader async exception behavior is incomplete if no producer populates `MList`. `end` uses `cend` while `begin` uses `begin`; this should be compatible for const access but depends on iterator typedefs.

## Test/Build Signals
No listed tests target async exception lists. Future queue error tests should verify list population and iteration.
