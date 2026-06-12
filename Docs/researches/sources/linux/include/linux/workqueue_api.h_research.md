# Research: sources/linux/include/linux/workqueue_api.h

## Purpose
This header is a forwarding shim that includes `linux/workqueue.h`. It provides the full workqueue public API under an alternate include name.

## Important APIs/data structures
- It defines no independent APIs or data structures.
- Consumers receive everything from `linux/workqueue.h`, including `work_struct`, delayed/RCU work wrappers, workqueue flags, initializers, queueing, flushing, cancellation, and allocation helpers.

## Control flow
There is no separate control flow. Preprocessing this file includes `workqueue.h`, after which normal workqueue initialization, queueing, worker execution, and teardown flows apply.

## Dependencies
The only direct dependency is `linux/workqueue.h`. All additional dependencies are inherited from that header.

## Integration points
Any code including `linux/workqueue_api.h` integrates with the standard workqueue subsystem through this alias header. It can serve as an API-split compatibility include.

## Risks
Because the header has no include guard of its own, it relies on `workqueue.h` guards. Changes in `workqueue.h` are exposed directly to these consumers, with no independent compatibility layer.

## Test/build signals
The build signal is successful compilation of users that include `linux/workqueue_api.h` without also directly including `linux/workqueue.h`. There are no runtime signals separate from workqueue behavior.
