# Research: sources/linux/io_uring/waitid.h

## Purpose
Declares io_uring waitid async state and operation/cancellation hooks.

## Important APIs/Data Structures
Includes `../kernel/exit.h` for `struct wait_opts`. `struct io_waitid_async` stores the owning request and wait options. Declares `io_waitid_prep`, `io_waitid`, `io_waitid_cancel`, and `io_waitid_remove_all`.

## Control Flow
Prep allocates/fills `io_waitid_async`; issue either completes immediately or arms wait state; cancel/remove functions detach and complete pending waitid requests.

## Dependencies
Relies on kernel exit/wait internals and core io_uring context/request/cancel types.

## Integration Points
Used by operation dispatch and ring/task cancellation paths.

## Risks
This header exposes internal wait structures to io_uring code, so kernel exit API changes can break it. The async state owns pid refs that implementation cleanup must release.

## Test/Build Signals
Build signal is compatibility with wait internals. Runtime signals are async waitid completion and cancellation.
