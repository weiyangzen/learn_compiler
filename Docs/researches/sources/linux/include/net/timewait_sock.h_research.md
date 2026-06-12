# Research: sources/linux/include/net/timewait_sock.h

## Purpose
This small header defines protocol-specific allocation metadata for time-wait sockets. It lets protocol implementations describe which slab cache and object size should be used for their TIME_WAIT socket representation.

## Important APIs/Data Structures
- `struct timewait_sock_ops` contains `twsk_slab`, `twsk_slab_name`, and `twsk_obj_size`.
- Included headers provide slab allocation, bug helpers, and base socket definitions used by time-wait code outside this file.

## Control Flow
There is no direct executable flow. Protocol setup code fills a `timewait_sock_ops` instance, and generic time-wait allocation/free paths use the slab pointer and object-size metadata to manage protocol-specific time-wait socket objects.

## Dependencies
The header depends on Linux slab allocation APIs, bug/assertion support, and `net/sock.h` for socket type relationships. It assumes the implementation side creates and destroys the named `kmem_cache`.

## Integration Points
TCP and other inet protocols can expose `timewait_sock_ops` to generic time-wait infrastructure. The fields integrate with per-protocol socket lifecycle, TIME_WAIT timers, and object-cache initialization.

## Risks
Wrong object size or slab cache selection can cause memory corruption or leaks. The header does not encode ownership rules for `twsk_slab_name` or cache lifetime, so initialization and teardown must be coordinated by implementation code.

## Test/Build Signals
Build signal is successful inclusion by protocol time-wait code. Runtime validation should exercise connection close into TIME_WAIT, time-wait allocation/free under stress, slab cache teardown, and debug-slab/object-size checks.
