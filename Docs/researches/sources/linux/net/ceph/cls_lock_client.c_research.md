# Research: sources/linux/net/ceph/cls_lock_client.c

## Purpose
Implements client-side helpers for the Ceph RADOS object-class `lock` interface: lock, unlock, break lock, set cookie, get lock info, and assert lock state in an OSD request.

## Important APIs and Data Structures
Exports `ceph_cls_lock()`, `ceph_cls_unlock()`, `ceph_cls_break_lock()`, `ceph_cls_set_cookie()`, `ceph_cls_lock_info()`, `ceph_cls_assert_locked()`, and `ceph_free_lockers()`. It decodes `struct ceph_locker` arrays and uses `struct ceph_object_id`, `struct ceph_object_locator`, `struct ceph_osd_client`, and `struct ceph_osd_request`.

## Control Flow
Each mutation helper computes a page-sized encoded request, allocates a page, encodes an object-class operation payload with `ceph_start_encoding()` and strings, calls `ceph_osdc_call()` with the `lock` class and method name, then frees the page. `ceph_cls_lock_info()` also allocates a reply page and decodes lockers, type, and tag. `ceph_cls_assert_locked()` attaches encoded class request pages to an existing OSD request operation.

## Dependencies
Depends on Ceph encode/decode helpers, OSD client calls, page-vector helpers, object-class protocol layout, and entity address/name decoding.

## Integration Points
Used by higher-level Ceph clients needing distributed object locks. It bridges in-kernel callers to OSD object-class methods without exposing raw encoding details.

## Risks
All encoded operations must fit in one page; long lock names, cookies, tags, or descriptions return `-E2BIG`. Decode failure paths must free partially allocated locker cookies. Caller owns `tag` and locker arrays after successful info decode.

## Test/Build Signals
Builds with `cls_lock_client.o`. Test all methods against a Ceph cluster or mocked OSD call, oversized inputs, decode truncation, multi-locker replies, and `assert_locked` request attachment cleanup.
