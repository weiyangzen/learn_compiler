# Research: sources/linux/net/ceph/Makefile

## Purpose
Declares how the Ceph core library object is built and which translation units are linked into `libceph.o`.

## Important APIs and Data Structures
The make target is `obj-$(CONFIG_CEPH_LIB) += libceph.o`. `libceph-y` lists messenger, monitor, OSD, CRUSH, auth, crypto, debugfs, string, page-vector, snapshot, and protocol-version source objects.

## Control Flow
Kbuild includes `libceph.o` only when `CONFIG_CEPH_LIB` is enabled. The `libceph-y` list is ordered to aggregate all common Ceph client support into a single built-in or module object.

## Dependencies
Depends on Kbuild and the Kconfig symbol from `sources/linux/net/ceph/Kconfig`. Source-level dependencies include the messenger, auth, CRUSH, OSD map/client, and utility objects in this directory and `crush/`.

## Integration Points
Consumers link against symbols exported by this aggregate library. Adding a source file that exports library functionality requires adding its object here; removing one can produce unresolved symbols for CephFS, RBD, or internal libceph users.

## Risks
Because this is the authoritative object list, omissions silently exclude code until link time. Authentication depends on `auth.o`, `auth_none.o`, `auth_x.o`, `crypto.o`, and `armor.o` all being present together.

## Test/Build Signals
The main signal is successful kernel/module link for `CONFIG_CEPH_LIB=y` and `m`. `make M=net/ceph` or full kernel builds should catch missing objects and unresolved exported symbols.
