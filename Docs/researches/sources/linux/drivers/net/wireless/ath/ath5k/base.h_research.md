# Research: sources/linux/drivers/net/wireless/ath/ath5k/base.h

## Purpose

This header exposes the ath5k driver-level interface shared between the mac80211 operation layer and the runtime implementation in `base.c`. It defines software buffer and VIF bookkeeping structures, silicon revision-name metadata, VIF iteration state, lifecycle/function prototypes, and small hardware capability macros.

## Important APIs/Data Structures

- `struct ath5k_buf` binds a list node, DMA descriptor address, skb, mapped skb address, and cached retry rates for a single RX/TX/beacon buffer.
- `struct ath5k_vif` stores per-VIF association state, opmode, beacon slot, and beacon buffer pointer.
- `struct ath5k_vif_iter_data` accumulates MAC-mask, active address, association, opmode, and STA-count data while iterating active mac80211 interfaces.
- `struct ath5k_srev_name` maps hardware revision values to printable MAC/radio names.
- Prototypes expose `ath5k_start()`, `ath5k_stop()`, `ath5k_chan_set()`, beacon helpers, BSSID/opmode updates, skb buffer cleanup, TX queueing, chip-name lookup, and top-level init/deinit.

## Control Flow

- mac80211-facing code calls `ath5k_start()` and `ath5k_stop()` through the driver's operation table, then calls channel, beacon, and TX helpers as configuration and traffic change.
- VIF changes feed `ath5k_update_bssid_mask_and_opmode()`, which uses `ath5k_vif_iter()` and `struct ath5k_vif_iter_data` to combine interface state.
- TX/RX teardown paths call `ath5k_txbuf_free_skb()` and `ath5k_rxbuf_free_skb()` on `struct ath5k_buf` instances allocated by `base.c`.
- Probe/remove paths use `ath5k_init_ah()` and `ath5k_deinit_ah()` as the main integration boundary with bus-specific code.

## Dependencies

- The header forward-declares mac80211 and ath5k types to avoid pulling in the full implementation surface.
- It depends on enum constants and fields from `ath5k.h` for capability macros such as `ath5k_hw_hasbssidmask()` and `ath5k_hw_hasveol()`.
- List, DMA, skb, and rate members assume Linux kernel networking and DMA types are already available through including translation units.

## Integration Points

- `base.c` implements every function declared here and owns allocation of `struct ath5k_buf` pools.
- mac80211 operation implementations elsewhere in ath5k can include this file to call runtime helpers without including `base.c` internals.
- `debug.c` includes this header to inspect `struct ath5k_buf`, queue state, and helper declarations.
- Bus attach code calls `ath5k_init_ah()` and `ath5k_deinit_ah()` after creating or before freeing hardware state.

## Risks

- The macros `ath5k_hw_hasbssidmask(_ah)` and `ath5k_hw_hasveol(_ah)` reference `ah` rather than `_ah`, so they depend on a local variable named `ah`; this is fragile and should be handled carefully in any refactor.
- `struct ath5k_buf` is shared across RX, TX, and beacon contexts, so assumptions about which fields are valid depend on ownership and queue state.
- `struct ath5k_vif` lives in mac80211 `vif->drv_priv`; size changes must remain coordinated with `hw->vif_data_size`.
- This is a narrow but important ABI inside the driver, so changing prototypes affects bus glue, mac80211 callbacks, debug code, and base runtime code.

## Test/Build Signals

- Build signal: compile all ath5k objects after changes to ensure the forward declarations and prototypes remain sufficient.
- Runtime signal: successful interface add/remove, multi-VIF address mask updates, TX completion, and beacon update paths validate the shared structures.
- Debug signal: `debug.c` queue and descriptor dump helpers compiling and running confirm `struct ath5k_buf` compatibility.
- Failure signal: compiler errors around `ah` in capability macros or mismatched VIF private data are strong indicators of header contract drift.
