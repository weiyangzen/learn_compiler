# Research: sources/linux/tools/testing/selftests/lsm/common.c

## Purpose
This file implements shared helpers for LSM selftests. It reads current security attributes from procfs, reads the active LSM list from sysfs, and counts label-oriented LSMs whose attributes are expected to support process context operations.

## Important APIs/Data Structures
`read_proc_attr()` builds `/proc/self/attr/<attr>`, opens it, reads into a caller buffer, NUL-terminates it, and strips a trailing newline. `read_sysfs_lsms()` reads `/sys/kernel/security/lsm`. `attr_lsm_count()` counts occurrences of `selinux`, `smack`, and `apparmor` in the sysfs list.

## Control Flow
Each reader allocates or opens the necessary path, reads data, validates that it fit in the buffer, terminates it, and returns `0` or `-1`. `attr_lsm_count()` allocates one page, populates it via `read_sysfs_lsms()`, scans for known names, and returns the count.

## Dependencies
It depends on procfs, securityfs mounted at `/sys/kernel/security`, standard C file APIs, and `<linux/lsm.h>` constants used by the including tests.

## Integration Points
All three LSM syscall tests include `common.h` and link this implementation. The helpers provide an oracle for comparing syscall results against procfs/sysfs-visible LSM state.

## Risks
`attr_lsm_count()` leaks the allocated buffer on the `read_sysfs_lsms()` failure path. Counting via substring search can overmatch unexpected names, though current LSM names are fixed. Buffer-size equality is treated as failure to avoid unterminated data.

## Test/Build Signals
Build success confirms helper declarations match `common.h`. Runtime failures in these helpers surface as assertion failures in the LSM tests, often indicating missing securityfs/procfs entries or an environment without label-based LSMs.
