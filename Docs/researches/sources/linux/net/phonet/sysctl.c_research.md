# Research: sources/linux/net/phonet/sysctl.c

## Purpose

`sysctl.c` implements `/proc/sys/net/phonet/local_port_range`, the configurable dynamic port range used by Phonet autobind.

## Important APIs and Data Structures

`local_port_range` stores the current inclusive range, with min/max validation arrays spanning `0..1023`. `local_port_range_lock` is a seqlock protecting lockless readers. `phonet_get_local_port_range()` is the exported reader used by port allocation. `proc_local_port_range()` is the sysctl handler. `phonet_sysctl_init()` and `phonet_sysctl_exit()` register/unregister the table.

## Control Flow

Writers enter through the sysctl handler, copy the current range into a temporary table, run `proc_dointvec_minmax()`, reject reversed ranges, and publish valid values under the write side of the seqlock. Readers loop with `read_seqbegin()`/`read_seqretry()` until they see a consistent range. Init registers the table under `net/phonet` in `init_net`; exit unregisters it.

## Dependencies

The file depends on Linux sysctl support, seqlocks, Phonet socket headers, and `socket.c` port allocation through `phonet_get_local_port_range()`.

## Integration Points

`pn_sock_get_port()` uses the configured range to find free dynamic Phonet ports during autobind or bind-to-port-zero. Administrators can tune this through proc sysctl when Phonet is enabled.

## Risks

The range is global to `init_net` rather than per network namespace, matching the registration here but worth noting for namespace expectations. Writers must preserve `min <= max`, and readers must not observe torn updates. Port allocation can fail with `-EADDRINUSE` if the configured range is too small or fully occupied.

## Test and Build Signals

Validation should read/write `/proc/sys/net/phonet/local_port_range`, reject reversed or out-of-bounds values, verify autobind uses the updated range, and run concurrent autobind/sysctl updates under lockdep/KCSAN. Build requires sysctl support used by the Phonet core object.
