# Research: sources/llvm-project/libsycl/src/event.cpp

## Purpose
This file implements the public `sycl::event` facade over `detail::EventImpl`.

## Important APIs/Data Structures
It defines `event::get_backend`, static `event::wait(const std::vector<event>&)`, and instance `event::wait`.

## Control Flow
`get_backend` and instance `wait` delegate directly to the implementation pointer. Static wait loops over a copy of each event in the input vector and waits them one by one.

## Dependencies
The file includes the internal public event header and `detail/event_impl.hpp`.

## Integration Points
Any queue submission or future asynchronous API returning events uses this facade for user-visible waits and backend reporting.

## Risks
Static wait is serial and does not attempt batching or backend-level multi-event wait. Copying each event in the range is harmless for shared impls but unnecessary.

## Test/Build Signals
Listed tests do not directly exercise events. Event behavior needs queue submission tests to validate real backend synchronization.
