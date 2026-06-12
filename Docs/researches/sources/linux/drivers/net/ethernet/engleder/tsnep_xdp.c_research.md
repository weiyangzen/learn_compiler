# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_xdp.c

## Purpose
`tsnep_xdp.c` provides the control-plane hooks for installing XDP programs and binding or unbinding AF_XDP zero-copy pools on TSNEP queues. Packet execution and TX/RX data-path details live in `tsnep_main.c`.

## Important APIs/Data Structures
- `tsnep_xdp_setup_prog()` atomically swaps `adapter->xdp_prog` and drops the old BPF program reference.
- `tsnep_xdp_setup_pool()` dispatches to enable or disable an XSK pool based on whether `pool` is non-null.
- `tsnep_xdp_enable_pool()` validates queue IDs, requires matching TX/RX queue pairs, DMA maps the pool, and calls `tsnep_enable_xsk()`.
- `tsnep_xdp_disable_pool()` obtains the pool by queue ID, calls `tsnep_disable_xsk()`, and DMA unmaps it.

## Control Flow
An XDP program setup request performs a single `xchg()` on the adapter program pointer and releases the previous program. AF_XDP enable validates that the queue exists for both RX and TX, verifies that the queue is a paired TX/RX queue, maps the user pool for DMA with skipped CPU sync, and asks the core driver to switch the queue into XSK mode. Disable reverses the switch and unmaps the pool.

## Dependencies
- Linux XDP/BPF program lifetime rules and AF_XDP `xsk_buff_pool` APIs.
- `tsnep_main.c` supplies `tsnep_enable_xsk()` and `tsnep_disable_xsk()` and consumes `adapter->xdp_prog` in the RX path.
- DMA mapping support from the TSNEP device.

## Integration Points
- Called from `ndo_bpf` in `tsnep_main.c` for `XDP_SETUP_PROG` and `XDP_SETUP_XSK_POOL`.
- Successful pool setup affects queue wakeups through `ndo_xsk_wakeup` and RX/TX zero-copy paths in `tsnep_main.c`.
- Errors are surfaced to netlink users of XDP and AF_XDP setup.

## Risks
- Program replacement does not reject any BPF program here; data-path limitations must be enforced elsewhere or by generic XDP validation.
- AF_XDP is only supported for queue IDs that are valid for both RX and TX and are true paired queues.
- DMA map failure must be followed by no queue state change; core enable failure must unmap the pool.
- The old BPF program reference is released immediately after swap, so readers rely on the expected RCU/BPF lifetime context.

## Test/Build Signals
- Attach and detach XDP programs with `ip link set dev <dev> xdp obj ...` and verify pass/drop/tx/redirect actions.
- Exercise AF_XDP zero-copy bind/unbind on valid and invalid queue IDs.
- Confirm failed pool mapping or queue mismatch returns errors without leaving `xsk_pool` installed.
