# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_xsk.h

## Purpose
`ice_xsk.h` declares the AF_XDP zero-copy interface used by the ice driver and provides stubs when XDP sockets are not compiled in. It also defines the transmit batching size for XSK descriptor production.

## Important APIs/Data Structures
`PKTS_PER_BATCH` is set to 8. The real API under `CONFIG_XDP_SOCKETS` declares XSK pool setup, zero-copy Rx cleaning, wakeup, Rx buffer allocation, XSK ring detection and cleanup, zero-copy Tx, XDP buffer reallocation, and queue-vector IRQ/NAPI helpers. It references `struct ice_vsi`, `struct ice_rx_ring`, `struct ice_tx_ring`, `struct ice_q_vector`, `struct xsk_buff_pool`, and `struct net_device`.

## Control Flow
The header uses `#ifdef CONFIG_XDP_SOCKETS` to expose real functions or inline fallbacks. Stubs return `-EOPNOTSUPP`, `false`, or `0` and perform no cleanup or IRQ/NAPI changes.

## Dependencies
It includes `ice_txrx.h`, which provides ring and queue-vector structures. The implementation depends on Linux XDP and AF_XDP headers, NAPI, and ice queue management.

## Integration Points
Netdev XDP setup, NAPI polling, queue restart paths, and `ndo_xsk_wakeup` include this header. Non-XSK builds can call these APIs safely but receive unsupported/no-op behavior.

## Risks
Callers must not interpret stub success values as actual XSK support. For example, zero-copy Rx cleaning returns `0` in non-XSK builds, and cleanup helpers are empty. The batch constant affects Tx loop assumptions and should remain aligned with descriptor ring handling.

## Test/Build Signals
Compile with `CONFIG_XDP_SOCKETS=y` and `n`. Runtime validation with XDP sockets enabled should cover pool setup, wakeup, Rx/Tx zero-copy, and cleanup; disabled builds should reject XSK setup through `-EOPNOTSUPP`.
