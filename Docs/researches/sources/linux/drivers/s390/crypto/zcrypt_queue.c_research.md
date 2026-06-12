# Research: sources/linux/drivers/s390/crypto/zcrypt_queue.c

## Purpose
This file manages zcrypt queue objects attached to AP queues. It provides common sysfs attributes, allocation/free/reference handling, online/offline control, queue registration into a zcrypt card, RNG device attachment, and unregister cleanup.

## Important APIs/Data Structures
Exported APIs are `zcrypt_queue_force_online()`, `zcrypt_queue_alloc()`, `zcrypt_queue_free()`, `zcrypt_queue_get()`, `zcrypt_queue_put()`, `zcrypt_queue_register()`, and `zcrypt_queue_unregister()`. Common sysfs attributes are `online` and `load`. Internally, `zcrypt_queue_attrs` and `zcrypt_queue_attr_group` define the sysfs group, and `zcrypt_queue_release()` is the kref release callback.

## Control Flow
Allocation creates a zeroed `zcrypt_queue`, allocates a reply buffer sized by the caller, initializes the list node and kref, and returns it. Registration locks the global zcrypt list, obtains the parent `zcrypt_card` from the AP card device data, increments its reference, links the queue to the card, creates sysfs attributes, and registers an RNG device if the operation table has `.rng`. Unregistration removes the queue from the card list, removes RNG support if needed, deletes sysfs attributes, drops the card reference, and drops the queue reference. The `online` sysfs store validates requested state against AP/card config and checkstop state, emits debug and uevent notifications, and flushes the AP queue when taking it offline.

## Dependencies
The file depends on Linux device/sysfs, atomic, kref, list, hw_random, debugfs/proc include context, AP bus queue functions, zcrypt debug macros, zcrypt API structures, and message type headers for operation awareness.

## Integration Points
CEX queue probes allocate and register queues through this file. Message handlers use the queue's AP queue, reply buffer, operation table, online flag, load, and parent zcrypt card. Higher-level zcrypt selection walks the queue lists linked here.

## Risks
Registration error unwinding must remove sysfs state and list membership exactly once. Online state combines AP config/checkstop state with zcrypt state, so user-visible online may differ from `zq->online`. Forced offline flushes in-flight AP queue work. Refcount misuse could leak or prematurely free queue objects.

## Test/Build Signals
`EXPORT_SYMBOL()` marks this as shared zcrypt infrastructure. Runtime signals are sysfs `online`/`load`, AP uevents, RNG registration when a queue supports RNG, and correct list membership under card probe/remove cycles.
