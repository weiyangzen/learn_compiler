# Research: sources/linux/drivers/net/can/usb/kvaser_usb/kvaser_usb.h

## Purpose
`kvaser_usb.h` is the shared interface for the Kvaser USB CAN driver. It defines common device state, per-netdevice state, protocol backend callbacks, constants, and helper functions used by the core, devlink support, and the Leaf/Hydra protocol implementations.

## Important APIs and Data Structures
`struct kvaser_usb` is the parent USB device state: it stores USB handles, interface, selected `driver_info`, backend config, endpoints, RX anchor, product metadata, channel count, firmware TX depth, card capabilities, RX buffers, and per-channel `nets[]`.

`struct kvaser_usb_net_priv` is the per-CAN-channel netdevice state. It embeds `can_priv`, devlink port data, cached bus error counters, backend-private `sub_priv`, completions for command replies, TX URB anchor, nominal/data busparams, and a flexible array of `kvaser_usb_tx_urb_context` entries.

`struct kvaser_usb_dev_ops` is the main backend contract. It supplies callbacks for SocketCAN mode and bittiming operations, busparam readback, error counters, endpoint setup, card/channel initialization, metadata discovery, LED control, chip start/stop/reset/flush, RX command dispatch, and CAN SKB to USB command conversion.

`struct kvaser_usb_driver_info` binds USB product IDs to a backend ops table, family, and quirks. `struct kvaser_usb_dev_cfg` describes CAN clock, timestamp frequency, and bittiming constants. The header also exports `kvaser_usb_hydra_dev_ops`, `kvaser_usb_leaf_dev_ops`, devlink ops, core USB send/receive helpers, TX unlinking, overflow-error creation, and timestamp conversion helpers.

## Control Flow
The header does not execute control flow itself, but it defines the dispatch shape used by `kvaser_usb_core.c`: probe selects a `kvaser_usb_driver_info`, calls backend discovery callbacks, allocates per-channel netdevices, and later routes netdev operations and USB RX completions through `kvaser_usb_dev_ops`. Backend files fill these callbacks with family-specific command protocols.

## Dependencies
The header depends on Linux completion, ktime, math64, spinlock, USB, devlink, CAN, and CAN device headers. Its timestamp helpers rely on little-endian conversion and `div_u64()`. Its maximum constants define memory allocation and array sizes shared by all implementation files.

## Integration Points
This is the main integration boundary between the common Kvaser USB core and protocol-specific backends. It also connects devlink metadata support to the parent `struct kvaser_usb` and connects SocketCAN per-channel state to USB command completions and TX echo tracking.

## Risks
Changing shared constants such as maximum channels, RX buffer size, or maximum TX URBs affects allocation sizes and backend assumptions. `struct kvaser_usb_net_priv` embeds a flexible TX context array, so allocations must use the correct `struct_size()`. The ops table permits optional callbacks; core code must continue guarding nullable operations. Timestamp helper units depend on backend-provided `timestamp_freq`, so inconsistent configs can produce incorrect hardware timestamps.

## Test and Build Signals
Successful build of the composite `kvaser_usb` module checks that declarations match definitions across core, devlink, Leaf, and Hydra files. Runtime signals include successful probing of different Kvaser families, correct devlink info output, valid timestamped SKBs, and no crashes from optional callback use on backends that do not support CAN FD or reset operations.
