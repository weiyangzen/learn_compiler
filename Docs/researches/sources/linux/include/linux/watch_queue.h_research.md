# Research: sources/linux/include/linux/watch_queue.h

## Purpose
This header defines the kernel watch queue infrastructure used to post structured notifications into user-mappable pipes. It covers watch queues, filters, watches, watched-object lists, and APIs for posting, adding, removing, sizing, filtering, and clearing queues.

## Important APIs/data structures
- `struct watch_type_filter` filters by notification type, subtype bitmask, and info mask/value.
- `struct watch_filter` holds an accepted-type bitmap and flexible array of per-type filters under RCU.
- `struct watch_queue` owns the pipe buffer, filters, contributory watches, preallocated notification pages, allocation bitmap, usage refcount, and lock.
- `struct watch` represents a subscription from an object into a queue and stores queue/list links, credentials, private pointer, internal ID, and refcount.
- `struct watch_list` is embedded in watched objects and stores watcher hlist plus a release callback.
- APIs include `__post_watch_notification()`, queue get/put/init/clear, watch init/add/remove, pipe size/filter setters, and list init/remove helpers.

## Control flow
A pipe is initialized as a watch queue and sized with preallocated notification storage. Watched objects initialize a `watch_list`, add `watch` entries to queues, and post notifications through `post_watch_notification()`. Filters are checked before delivery. Removal tears watches from objects and uses RCU for deferred freeing.

## Dependencies
The header depends on UAPI watch queue notification definitions, krefs, RCU, pipe internals, credentials, hlist/list primitives, spinlocks, and user-copy types for filter setup.

## Integration points
Key/keyring notifications and other watched kernel objects can publish events through `watch_list`. Pipe code provides the user-visible buffer and control interface. Credential checks and IDs allow source attribution and filtering.

## Risks
RCU lifetime rules are critical for filters, queues, watches, and watch lists. Notification storage is preallocated; sizing errors can cause dropped events or allocation failures. Filter flexible-array parsing from userspace must be validated by implementations. In non-`CONFIG_WATCH_QUEUE` builds, initialization returns `-ENOPKG`.

## Test/build signals
Build with and without `CONFIG_WATCH_QUEUE`. Runtime signals include pipe watch queue initialization, filter installation, notification delivery with subtype/info filtering, watch removal under concurrent posting, and RCU-clean teardown.
