# Research: sources/linux/include/linux/ceph/cls_lock_client.h

## Purpose
Declares the client-side helpers and option structure for Ceph object-class locking operations implemented through OSD class calls.

## Important APIs/Data Structures
- `struct ceph_cls_lock` holds lock name, type, cookie, tag, description, duration, flags, and waiter count.
- `ceph_cls_lock()` requests an object lock using a `ceph_osd_client`, object id, locator, and lock options.
- `ceph_cls_unlock()` releases a named lock for a cookie.
- `ceph_cls_break_lock()` breaks another client's lock using locker identity, cookie, and blocklist behavior.

## Control Flow
Callers populate `ceph_cls_lock`, pass object addressing through `ceph_object_id`/`ceph_object_locator`, and the implementation packages an OSD class request. Lock, unlock, and break-lock paths complete through the OSD client request lifecycle.

## Dependencies
Includes `osd_client.h`, which brings in object identifiers, locators, request machinery, and messenger integration.

## Integration Points
RBD and other RADOS users can use these declarations to coordinate exclusive access through object-class methods. The helpers are thin API boundaries over `ceph_osdc_call()`-style class execution.

## Risks
Lock ownership is string/cookie based; wrong cookie, tag, or entity values can leave locks orphaned or break a valid peer's lock. Duration and flags must match object-class expectations. Network or map errors propagate through OSD client paths.

## Test/Build Signals
Build signals include unresolved class-lock helper declarations. Runtime tests should exercise lock acquisition, duplicate acquisition, unlock, break-lock, waiter reporting, and OSD error propagation.
