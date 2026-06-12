# Research: sources/linux/tools/testing/selftests/filesystems/nsfs/pidns.c

## Purpose
This standalone test validates `NS_GET_PARENT` for child PID and user namespaces and verifies permission denial when walking above the current namespace boundary.

## Important APIs/Data Structures
It defines `NS_GET_USERNS`, `NS_GET_PARENT`, and a small aligned stack container `struct cr_clone_arg` for `clone()`.

## Control Flow
The program clones a child in new user and PID namespaces. For the child's `pid` and `user` namespace descriptors, it calls `NS_GET_PARENT`, compares the returned fd inode to the parent's corresponding namespace, and then asserts that getting the parent of that returned namespace fails with `EPERM`. Finally it kills and waits for the child.

## Dependencies
It depends on `clone(CLONE_NEWUSER | CLONE_NEWPID)`, procfs namespace descriptors, nsfs ioctls, `prctl(PR_SET_PDEATHSIG)`, and signal cleanup.

## Integration Points
It is one of the nsfs generated programs and focuses on parent namespace traversal rules.

## Risks
User/PID namespace creation may be disabled or require privileges. The fixed small clone stack is adequate for the sleeping child but would be unsafe for complex child code.

## Test/Build Signals
Success is exit status zero; failures print contextual errno diagnostics.
