# Research: sources/linux/tools/testing/selftests/net/af_unix/scm_rights.c

## Purpose
This kselftest stresses AF_UNIX `SCM_RIGHTS` garbage collection and the `SO_PASSRIGHTS` disable path. It sends file descriptors through cyclic graph patterns to ensure in-flight sockets are reclaimed and disabled receivers reject rights passing.

## Important APIs/Data Structures
The fixture stores up to 32 fds. Variants cover datagram, stream, stream with `MSG_OOB`, listener-based stream sockets, and disabled `SO_PASSRIGHTS`. `count_sockets()` reads `/proc/net/protocols` for the `UNIX` or `UNIX-STREAM` socket count. `__send_fd()` builds an `SCM_RIGHTS` control message containing two copies of one fd.

## Control Flow
Each non-disabled setup unshares a network namespace and verifies the relevant socket count starts at zero. Tests create socketpairs or connected listener/client pairs, send fd references in self-reference, triangle, cross-edge, and SCC-backtracking patterns, then close all sockets. Teardown waits briefly and checks the socket count returns to zero. Disabled variants set `SO_PASSRIGHTS` to zero and expect `sendmsg` to fail with `EPERM`.

## Dependencies
It depends on AF_UNIX rights passing, network namespace support, `/proc/net/protocols`, and `SO_PASSRIGHTS` kernel support.

## Integration Points
This binary is part of AF_UNIX selftests and targets kernel garbage collection of cycles created by descriptor passing.

## Risks
The `/proc/net/protocols` count is global to the namespace and timing-sensitive, hence the teardown sleep. Disabled behavior is newer and can fail on kernels without the option.

## Test/Build Signals
Pass means all graph shapes close without leaked socket counts and disabled variants reject `SCM_RIGHTS`. Failures suggest GC regressions, rights-permission regressions, or namespace/proc accounting issues.
