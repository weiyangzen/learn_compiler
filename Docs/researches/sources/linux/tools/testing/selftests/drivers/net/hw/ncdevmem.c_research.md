# Research: sources/linux/tools/testing/selftests/drivers/net/hw/ncdevmem.c

## Purpose
implements a netcat-like TCP device-memory tool backed by udmabuf, netdev generic netlink, ethtool netlink, flow steering, validation, and MSG_SOCK_DEVMEM receive paths.

## Important APIs/Data Structures
- Functions/classes: `pr_err`, `udmabuf_free`, `udmabuf_memcpy_to_device`, `udmabuf_memcpy_from_device`, `print_nonzero_bytes`, `validate_buffer`, `__run_command`, `run_command`, `ethtool_add_flow`, `rxq_num`, `reset_flow_steering`, `restore_ring_config`.
- Data structures: `memory_buffer`, `memory_provider`.
- Constants/macros: `_GNU_SOURCE`, `__EXPORTED_HEADERS__`, `__iovec_defined`, `PAGE_SHIFT`, `TEST_PREFIX`, `NUM_PAGES`, `MSG_SOCK_DEVMEM`, `MAX_IOV`.

## Control Flow
Parses command-line mode, allocates udmabuf-backed memory, programs netdev/ethtool state and flow steering, then runs a listener or connector loop using poll, send/recv, cmsg/error-queue handling, and optional payload validation before resetting steering/RSS state.

## Dependencies
- `<linux/uio.h>`
- `<stdarg.h>`
- `<stdio.h>`
- `<stdlib.h>`
- `<unistd.h>`
- `<stdbool.h>`
- `<string.h>`
- `<errno.h>`
- `<fcntl.h>`
- `<limits.h>`
- `ip`
- `ethtool`
- `ping`
- `udmabuf`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Build signal is successful kselftest compilation with the Linux headers used by this tree; runtime signal is kselftest TAP output, skip/fail exit codes, and helper-specific assertions.
