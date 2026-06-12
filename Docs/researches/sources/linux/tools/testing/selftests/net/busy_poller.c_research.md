# Research: sources/linux/tools/testing/selftests/net/busy_poller.c

## Purpose
`busy_poller.c` is a userspace helper for network selftests that configures per-epoll busy-poll parameters and NAPI queue parameters, then accepts a TCP connection and writes all received bytes to an output file. It exercises the kernel's epoll busy-poll ioctls together with the netdev generic-netlink NAPI configuration API.

## Important APIs and Data Structures
The file defines a fallback `struct epoll_params` plus `EPIOCSPARAMS` and `EPIOCGPARAMS` when libc headers do not provide them. Runtime configuration is stored in `cfg_*` globals for bind address, port, output file, epoll event capacity, interface index, busy-poll usecs/budget/preference, and NAPI knobs.

Important helpers are `parse_opts()`, `epoll_ctl_add()`, `setnonblock()`, `write_chunk()`, `setup_queue()`, and `run_poller()`. `setup_queue()` uses generated YNL netdev objects such as `netdev_napi_get_req_dump`, `netdev_napi_get_list`, and `netdev_napi_set_req`.

## Control Flow
`main()` parses options, configures the first NAPI instance found for the requested interface index, and enters the poller. `run_poller()` opens the output file, creates a nonblocking TCP listener, applies `SO_REUSEADDR`, binds/listens, creates an epoll instance, sets `EPIOCSPARAMS`, and registers the listener. The event loop accepts one or more connections and registers each accepted socket for edge-triggered read and hangup notifications. Readable connection events are drained until `read()` stops returning data, and hangups remove the fd, close the output file, and return.

## Dependencies
This helper depends on standard socket, epoll, ioctl, and file APIs. It also depends on kernel UAPI definitions for generic netlink and generated local YNL headers `ynl.h` and `netdev-user.h`. At runtime it needs a kernel that supports epoll busy-poll ioctls and netdev NAPI netlink operations.

## Integration Points
The command-line contract is designed for shell selftests to provide an interface index and NAPI/busy-poll parameters. The output file is the observable data sink used by surrounding tests to verify that traffic reached the poller.

## Risks
`setup_queue()` assumes at least one NAPI object and uses only the first returned object. `parse_opts()` uses `strtoull()` without validating trailing characters. The listener `bind()` calls `error(0, ...)`, so bind failure logs but does not exit immediately. The event loop handles `read()` termination generically and does not distinguish `EAGAIN` from real errors.

## Test and Build Signals
Build signals include successful compilation against local kernel headers, YNL generated netdev userspace headers, and epoll ioctl constants. Runtime success requires root or sufficient netlink privileges, a valid `-i` interface index, and an output path. Failure modes surface through `error()` exits.
