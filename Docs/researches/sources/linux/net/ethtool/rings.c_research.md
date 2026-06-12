# Research: sources/linux/net/ethtool/rings.c

## Purpose
Provides ethtool netlink GET/SET handling for NIC ring parameters: RX/TX pending counts, RX buffer length, TCP data split, CQE size, TX/RX push, TX push buffer length, and header-data-split threshold.

## Important APIs/Data Structures
- `struct rings_reply_data` carries userspace `ethtool_ringparam`, kernel-only `kernel_ethtool_ringparam`, and `supported_ring_params`.
- `ethnl_rings_get_policy` and `ethnl_rings_set_policy` validate netlink attributes.
- `ethnl_rings_request_ops` wires the handler to `ETHTOOL_MSG_RINGS_GET`, `ETHTOOL_MSG_RINGS_NTF`, and set validation.
- Driver entry points are `get_ringparam()` and `set_ringparam()`.

## Control Flow
`rings_prepare_data()` requires `get_ringparam`, copies supported ring capability bits, initializes HDS fields from `dev->cfg`, and calls the driver under `ethnl_ops_begin()/complete()`. `rings_reply_size()` reserves space for all possible attributes. `rings_fill_reply()` emits maxima, current values, and optional kernel-only parameters when supported.

SET first rejects unsupported optional attributes based on `ops->supported_ring_params`. `ethnl_set_rings()` reads current config, applies netlink updates into local structures, rejects no-op updates early, validates TCP data split conflicts with single-buffer XDP and memory-provider channels, checks pending counts and HDS thresholds against maxima, validates TX push buffer length, stores pending HDS config in `dev->cfg_pending`, then calls the driver.

## Dependencies
- `net/netdev_queues.h` for queue/XDP helper declarations.
- Etthool netlink helper update functions such as `ethnl_update_u32()` and `ethnl_update_u8()`.
- Device configuration fields `dev->cfg` and `dev->cfg_pending`.
- Driver-advertised `ETHTOOL_RING_USE_*` capability bits.

## Integration Points
- Etthool netlink core dispatches through `ethnl_rings_request_ops`.
- Uses common netdev validation helpers `dev_xdp_sb_prog_count()` and `dev_get_min_mp_channel_count()` to coordinate with XDP and memory-provider state.
- Set success returns `1`, enabling ethtool notification via `ETHTOOL_MSG_RINGS_NTF`.

## Risks
- The reply-size expression around `_RINGS_CQE_SIZE`, `_RINGS_TX_PUSH`, and `_RINGS_RX_PUSH` is dense and easy to mis-parenthesize when adding attributes.
- `set_ringparam()` is given local structures after `dev->cfg_pending` is updated; failed drivers must not leave inconsistent pending state.
- Capability bits must stay synchronized with driver behavior or userspace may be allowed to request unsupported hardware features.

## Test/Build Signals
- Compiles with the ethtool netlink subsystem.
- Extack strings cover unsupported optional settings, invalid ring maxima, TCP data split/XDP conflicts, memory-provider conflicts, and TX push buffer length overflow.
- No file-local unit tests are present.
