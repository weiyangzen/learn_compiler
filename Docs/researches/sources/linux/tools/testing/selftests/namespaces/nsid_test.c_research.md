# Research: sources/linux/tools/testing/selftests/namespaces/nsid_test.c

## Purpose
This file tests stable namespace ID reporting through nsfs ioctls across all major namespace types. It verifies that each current namespace has a nonzero ID, that repeated `NS_GET_ID` calls are stable, and that newly created child namespaces have IDs distinct from the parent's namespace.

## Important APIs/Data Structures
The test fixture `FIXTURE(nsid)` tracks a child PID for cleanup. The principal APIs are `open("/proc/.../ns/<type>")`, `ioctl(NS_GET_ID)`, `ioctl(NS_GET_MNTNS_ID)` for the mount namespace basic case, `unshare(CLONE_NEW*)`, `setns()` for the network namespace cookie check, and `getsockopt(SO_NETNS_COOKIE)` for network namespace ID/cookie equivalence.

## Control Flow
For each namespace type, a basic test opens the current namespace descriptor and asserts a stable nonzero ID. A paired fixture test forks a child that unshares the target namespace, signals success or skip through a pipe, and pauses so the parent can open `/proc/<child>/ns/<type>` and compare IDs. PID and time namespace tests fork a grandchild because those namespace memberships take effect for children. Network tests additionally compare namespace IDs against socket `SO_NETNS_COOKIE` values.

## Dependencies
The file depends on procfs namespace entries, Linux nsfs ioctls, socket options, kselftest harness support, and permissions for individual namespace creation. It includes general system headers for polling, epoll, resources, Unix sockets, and mounts, though the exercised paths are centered on namespace IDs.

## Integration Points
This suite validates the identity primitive used by many other namespace tests that pass IDs through pipes or compare IDs returned by `listns()`. The network cookie checks connect nsfs namespace IDs with socket-level namespace identity.

## Risks
Some namespace types require privileges or kernel support. Time and PID namespaces require special process flow, and stale grandchild cleanup could affect fixture teardown. The network test temporarily enters the child network namespace and must restore the parent namespace.

## Test/Build Signals
Passing tests produce nonzero stable IDs and distinct parent/child IDs for created namespaces. Skip signals include permission denial or unavailable time namespace support. A mismatch between `NS_GET_ID` and `SO_NETNS_COOKIE` indicates an identity regression for network namespaces.
