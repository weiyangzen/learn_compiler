# Research: sources/linux/drivers/net/ethernet/sfc/ef100_tx.h

## Purpose
Declares the EF100 TX datapath operations used by queue setup, event handling, and SKB enqueue code.

## Important APIs/Data Structures
- `ef100_tx_probe()`, `ef100_tx_init()`, and `ef100_tx_write()` cover queue allocation, hardware init, and descriptor posting.
- `ef100_ev_tx()` handles TX completion events.
- `ef100_enqueue_skb()` and `__ef100_enqueue_skb()` enqueue packets, with the latter accepting an optional representor.
- Includes `ef100_rep.h` so representor-aware enqueue can reference `struct efx_rep`.

## Control Flow
The header contains declarations only. Runtime dispatch is implemented in `ef100_tx.c` and connected through EF100 NIC-type or transmit call sites.

## Dependencies
- `net_driver.h` supplies queue, channel, SKB, and netdev types.
- `ef100_rep.h` supplies representor type declarations.

## Integration Points
- Included by `efx.h` to let common transmit code call EF100 enqueue helpers.
- Used by EF100 queue initialization and event processing.

## Risks
- Changing enqueue signatures would affect both PF and representor TX paths.
- Exposing `__ef100_enqueue_skb()` requires callers to respect locking and SKB ownership rules documented in the implementation.

## Test/Build Signals
- Build linkage verifies the declarations match EF100 TX implementation.
- Transmit path tests or packet traffic exercise all exported declarations indirectly.
