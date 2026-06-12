# Research: sources/linux/drivers/s390/crypto/zcrypt_card.c

## Purpose

This file implements zcrypt card object lifetime, registration, unregistration, and common sysfs attributes. It is the card-level companion to zcrypt queue drivers, maintaining card entries in the global zcrypt card list and exposing card type, online state, and load.

## Important APIs/Data Structures

The file operates on `struct zcrypt_card`, which includes the AP card pointer, zcrypt queue list, refcount, online state, type information, RSA limits, speed ratings, load, and request count. Public functions are `zcrypt_card_alloc()`, `zcrypt_card_free()`, `zcrypt_card_get()`, `zcrypt_card_put()`, `zcrypt_card_register()`, and `zcrypt_card_unregister()`.

Sysfs attributes are `type`, `online`, and `load`. `online_store()` also propagates card online/offline changes to queues through `zcrypt_queue_force_online()`.

## Control Flow

Allocation zeroes the card object, initializes list heads, and initializes the kref. Registration adds the card to `zcrypt_card_list` under `zcrypt_list_lock`, marks it online, logs the registration, and creates the sysfs group on the underlying AP card device. If sysfs creation fails, registration removes the card from the global list.

Changing `online` validates requested state and the underlying AP card's configured/checkstop status. It updates the card, sends a card online uevent, gathers affected queues while holding `zcrypt_list_lock`, then releases the lock before sending queue uevents and dropping queue references. Unregistration removes the list entry, removes sysfs attributes, and drops the card reference.

## Dependencies

The implementation depends on Linux kref, sysfs, AP card state, AP uevents, zcrypt global list locking from `zcrypt_api.h`, queue force-online support, and zcrypt debug macros from `zcrypt_debug.h`.

## Integration Points

Card-specific AP drivers allocate and register zcrypt cards after probing hardware. `zcrypt_api.c` dispatches requests by iterating the global card list populated here. Queue objects are linked through each card's `zqueues` list and are affected by card online/offline sysfs writes.

## Risks

`online_store()` must not send uevents while holding the spinlock, so it builds a temporary queue list with references. Allocation of that list uses `GFP_ATOMIC` and may fail; queue online state can still be changed but per-queue uevents may be skipped. Register/unregister paths must keep list membership, sysfs lifetime, and krefs balanced.

## Test/Build Signals

Build requires zcrypt queue declarations and AP card helpers. Runtime tests should cover card registration, sysfs group creation failure unwind, type/load display, online toggling for configured and checkstopped cards, queue online propagation, uevent emission, and unregistration reference release.
