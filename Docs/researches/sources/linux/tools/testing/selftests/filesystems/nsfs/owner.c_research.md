# Research: sources/linux/tools/testing/selftests/filesystems/nsfs/owner.c

## Purpose
This standalone test validates `NS_GET_USERNS`, which returns the owning user namespace for another namespace descriptor, and verifies permission failures after entering a different user namespace.

## Important APIs/Data Structures
It defines `NS_GET_USERNS` manually and uses namespace file descriptors from `/proc/<pid>/ns/uts` and `/proc/<pid>/ns/user`. `pr_err` reports contextual errno failures.

## Control Flow
The parent forks a child that unshares UTS and user namespaces and sleeps. The parent opens the child's UTS namespace, asks for its owning user namespace, compares inode numbers against the child's user namespace, then walks to the initial owner and verifies further owner lookups fail with `EPERM`. After the parent unshares its own user namespace, it verifies access to the child's owner and initial owner is denied.

## Dependencies
It depends on user and UTS namespace creation, nsfs ioctls, procfs namespace paths, `prctl(PR_SET_PDEATHSIG)`, and process signaling.

## Integration Points
It is built by the nsfs Makefile and validates security boundaries for namespace owner discovery.

## Risks
Unprivileged user namespace restrictions can make child setup fail. The pipe is used as an EOF synchronization point rather than data transfer, which is terse but intentional.

## Test/Build Signals
Success is exit status zero. Failures print function/line context through `pr_err`.
