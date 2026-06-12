# Research: sources/linux/tools/testing/selftests/namespaces/listns_permissions_test.c

## Purpose
This file validates the permission model for `listns()`. It checks what namespaces unprivileged processes, processes with `CAP_SYS_ADMIN` in a user namespace, sibling user namespaces, parent user namespaces, and capability-dropped processes can see.

## Important APIs/Data Structures
The central API is `sys_listns()` with `struct ns_id_req`. Request fields under test include `ns_type` filters, `user_ns_id = 0` for global listing, specific user namespace IDs obtained by `ioctl(NS_GET_ID)`, and `LISTNS_CURRENT_USER`. Capability handling uses libcap APIs including `cap_get_proc()`, `cap_get_flag()`, `cap_set_flag()`, and `cap_set_proc()`, plus `prctl(PR_SET_NO_NEW_PRIVS)`.

## Control Flow
Most tests fork a child, call `setup_userns()`, create one or more owned namespaces, run `listns()` from a specific credential context, and send boolean/count results back to the parent through pipes. Sibling tests keep one child alive while a second child attempts to list its namespace. Parent/child user namespace tests create nested user namespaces and verify visibility of child user namespaces from a parent-capable context. The final test starts only if effective `CAP_SYS_ADMIN` is present, then drops it and checks that visibility does not increase.

## Dependencies
The file depends on the kselftest harness, libcap, `../filesystems/utils.h`, `wrappers.h`, procfs namespace descriptors, and kernel support for `LISTNS_CURRENT_USER`. It also requires namespace creation permissions for meaningful coverage.

## Integration Points
This is the policy counterpart to the functional `listns_test.c` suite. It exercises how namespace ownership and user namespace capabilities constrain the namespace tree exposed through `listns()`.

## Risks
Several tests only communicate compact status values from child to parent and may fail generically if child setup fails. Environments with disabled unprivileged user namespaces, missing `CAP_SYS_ADMIN`, or restricted procfs can reduce coverage through skips or setup failures. Capability-dropping behavior is process-local but must be kept isolated from tests that need privileges.

## Test/Build Signals
Passing results include unprivileged visibility of the process's own namespace, non-visibility of sibling-owned namespaces, visibility of owned namespaces with `CAP_SYS_ADMIN`, and reduced or equal visibility after dropping `CAP_SYS_ADMIN`. `ENOSYS` or missing capabilities should be interpreted as feature or environment gaps rather than code regressions.
