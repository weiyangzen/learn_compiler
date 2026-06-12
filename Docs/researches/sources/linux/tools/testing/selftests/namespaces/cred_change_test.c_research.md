# Research: sources/linux/tools/testing/selftests/namespaces/cred_change_test.c

## Purpose
This file stress-tests active namespace reference accounting across credential changes inside user namespaces. It verifies that operations that call into credential replacement paths do not leak active user namespace references and do not prematurely deactivate active namespaces.

## Important APIs/Data Structures
The tests use `struct ns_id_req` and `sys_listns()` to query active namespace IDs, `ioctl(NS_GET_ID)` to capture the ID of the current user namespace, and helper functions from `../filesystems/utils.h` such as `get_userns_fd()`. Credential APIs under test include `setuid()`, `setgid()`, `setresuid()`, `setreuid()`, `setregid()`, `setresgid()`, `setfsuid()`, and `setfsgid()`.

## Control Flow
Each test forks a child, creates one or more user namespaces, obtains the namespace ID through `/proc/self/ns/user`, sends the ID to the parent over a pipe, performs credential changes in the child, and exits. The parent uses `listns()` while the child is alive or after it exits to assert that active references are present during use and absent after all users exit. The nested-userns case records both parent and child namespace IDs and expects both to be listed while the child is alive.

## Dependencies
The file depends on the kselftest harness, Linux namespace UAPI in `<linux/nsfs.h>`, the local `wrappers.h` `listns()` wrapper, and filesystem utility helpers for creating mapped user namespaces. It also includes libcap headers, though the tested behavior is primarily credential and namespace lifecycle behavior.

## Integration Points
It integrates with active-reference tests by using `listns()` as the visibility oracle for active user namespaces. It complements `ns_active_ref_test.c` by focusing specifically on credential commit paths rather than file handles, bind mounts, or socket references.

## Risks
The tests are sensitive to host policy around unprivileged user namespaces and UID/GID mapping. Some credential changes may fail with `EPERM`; the tests tolerate that for individual calls but still require correct namespace lifecycle behavior. Cleanup failures or children exiting before IDs are transferred produce skips or assertion failures.

## Test/Build Signals
`ENOSYS` from `listns()` is treated as a skip. Passing signals include finding the child user namespace while it is active and not finding it after child exit. Failures indicate leaked active references, missing active propagation, or inability to create required user namespace mappings.
