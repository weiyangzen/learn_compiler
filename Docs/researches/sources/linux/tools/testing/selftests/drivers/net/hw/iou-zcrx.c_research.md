# Research: sources/linux/tools/testing/selftests/drivers/net/hw/iou-zcrx.c

## Purpose
is the C io_uring zero-copy receive helper that runs client/server flows for the Python zcrx test and exercises provided-buffer networking paths.

## Important APIs/Data Structures
- Functions/classes: `parse_address`, `get_refill_ring_size`, `setup_zcrx`, `add_accept`, `add_recvzc`, `add_recvzc_oneshot`, `process_accept`, `process_recvzc`, `server_loop`, `run_server`, `run_client`, `usage`.
- Data structures: `t_io_uring_zcrx_ifq_reg`.
- Constants/macros: `SKIP_CODE`, `AREA_SIZE`, `SEND_SIZE`, `min`, `min_t`, `ALIGN_UP`.

## Control Flow
Parses client/server options, configures io_uring rings and provided buffers, then either accepts and receives data with zero-copy receive semantics or connects and sends test payloads for the Python orchestrator.

## Dependencies
- `<assert.h>`
- `<errno.h>`
- `<error.h>`
- `<fcntl.h>`
- `<limits.h>`
- `<stdbool.h>`
- `<stdint.h>`
- `<stdio.h>`
- `<stdlib.h>`
- `<string.h>`
- `io_uring`

## Integration Points
Integrates with NIC hardware, ethtool/devlink/netlink control planes, generated YNL bindings, and the Python or shell kselftest networking helper libraries.

## Risks
Hardware tests depend on specific NIC capabilities, ethtool/devlink/netlink feature support, root privileges, remote endpoint setup, and stable link traffic counters; unsupported hardware should skip or xfail rather than fail.

## Test/Build Signals
Build signal is successful kselftest compilation with the Linux headers used by this tree; runtime signal is kselftest TAP output, skip/fail exit codes, and helper-specific assertions.
