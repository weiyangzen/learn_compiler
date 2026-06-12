# Research: sources/linux/include/xen/interface/io/9pfs.h

## Purpose
This header declares the Xen 9PFS transport ring interface. It provides the shared memory ring and index page types used to carry 9P filesystem packets between frontend and backend.

## Important APIs/Data Structures
The file includes `xen/interface/io/ring.h` and invokes `DEFINE_XEN_FLEX_RING_AND_INTF(xen_9pfs)`. That macro creates `struct xen_9pfs_data_intf`, `struct xen_9pfs_data`, and inline helpers such as `xen_9pfs_read_packet`, `xen_9pfs_write_packet`, `xen_9pfs_queued`, and pointer/mask helpers.

## Control Flow
The protocol uses two monodirectional flexible rings. Producers write packet bytes into the output half, advance producer indexes, and notify through the associated event channel outside this header. Consumers compare producer and consumer indexes, read packet bytes, and advance consumer indexes.

## Dependencies
It depends on `ring.h` for flexible-ring macros, which in turn requires standard integer types, `size_t`, `memcpy`, and `grant_ref_t` when the flexible helpers are instantiated.

## Integration Points
It integrates with XenStore transport setup for 9PFS and grant-table sharing of ring pages. It shares the same flexible-ring implementation style as pvcalls.

## Risks
The header defines transport mechanics but not 9P message framing rules. Callers must preserve packet boundaries above the byte-stream helpers. Ring-order sizing, grant references, and wrap-around handling must be consistent on both ends.

## Test/Build Signals
Build signals are successful macro expansion and availability of required declarations before inclusion. Runtime tests should send wrapped packets, full-ring packets, and empty-ring checks while verifying index accounting.
