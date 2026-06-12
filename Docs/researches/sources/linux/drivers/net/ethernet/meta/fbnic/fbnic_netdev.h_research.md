# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_netdev.h

## Purpose

This header defines the netdev-private state for FBNIC and declares the driver entry points that connect netdev, phylink, PTP, queue management, RX filtering, ethtool, and XDP helpers.

## Important APIs/Data Structures

- `struct fbnic_net` is the central per-netdev state. It stores XDP program state, TX/RX ring pointers, NAPI vectors, queue sizes, interrupt moderation settings, phylink/PCS state, AUI/FEC settings, PTP timestamp conversion cache, RSS tables/key/hash masks, accumulated queue stats, link-down count, hardware timestamp config, and pause state.
- Constants define maximum NAPI vectors, minimum RX descriptors per frame, and native tunnel GSO feature support.
- Declared lifecycle functions include `__fbnic_open()`, `fbnic_up()`, `fbnic_down()`, netdev allocation/registration/free functions, and queue reset helpers.
- Declared integration functions cover ethtool ops, PTP setup/teardown, RX mode programming, phylink wrappers, and split-frame XDP validation.

## Control Flow

The header shapes the control flow used by implementation files: PCI owns allocation and registration; netdev open/stop owns runtime resources; TX/RX owns NAPI/ring enablement; phylink owns link transitions; PTP owns clock setup and periodic timestamp refresh; RPC owns RSS/filter state held in `struct fbnic_net`.

## Dependencies

It includes kernel phylink and type headers plus driver-local `fbnic_csr.h`, `fbnic_rpc.h`, and `fbnic_txrx.h`. Those dependencies expose queue limits, RSS constants, CSR-derived hash options, and ring structures needed by `struct fbnic_net`.

## Integration Points

- Included by most FBNIC implementation files because `struct fbnic_net` is the shared netdev-private object.
- `fbnic_pci.c` uses netdev lifecycle, PTP, and up/down prototypes.
- `fbnic_txrx.c` reads queue sizes, pause state, XDP program, timestamp cache, and RSS-related queue counts.
- `fbnic_phylink.c` updates `aui`, `fec`, `phylink`, `pcs`, `tx_pause`, and `link_down_events`.

## Risks

- `FBNIC_MAX_NAPI_VECTORS`, TX/RX queue maxima, and array sizes must remain consistent with hardware and IRQ allocation; mismatches can cause out-of-bounds queue mapping.
- Timestamp cache fields have specific synchronization rules: `time_high` is read with `READ_ONCE`, while `time_offset` is protected by `time_seq` and writer-side `time_lock`.
- RSS and queue stats are shared across multiple files. Field additions require updating aggregation and stats reporting code.

## Test/Build Signals

- Compile failures in any FBNIC C file are likely if this header's shared structures or prototypes drift.
- Runtime validation should exercise queue count changes, RSS defaults, PTP timestamp conversion, XDP attach/detach, and phylink creation.
- Static review should verify that every pointer array indexed by queue count is capped by the matching maximum constant.
