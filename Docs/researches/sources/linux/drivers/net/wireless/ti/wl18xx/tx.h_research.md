# Research: sources/linux/drivers/net/wireless/ti/wl18xx/tx.h

## Purpose
Defines wl18xx TX memory/block constants, TX status bit layout, descriptor control flags, wide-channel rate marker, and the immediate completion prototype.

## Important APIs and Data Structures
- `WL18XX_TX_HW_BLOCK_SPARE` and `WL18XX_TX_HW_EXTRA_BLOCK_SPARE` configure extra firmware memory blocks per TX frame.
- `WL18XX_TX_HW_BLOCK_SIZE` defines the firmware TX memory block size used by block calculations.
- `WL18XX_TX_STATUS_DESC_ID_MASK` and `WL18XX_TX_STATUS_STAT_BIT_IDX` decode firmware TX completion bytes.
- `WL18XX_TX_CTRL_NOT_PADDED` marks TX descriptor padding behavior.
- `CONF_TX_RATE_USE_WIDE_CHAN` marks wide-channel rate masks.
- Declares `wl18xx_tx_immediate_complete`.

## Control Flow
No executable flow exists. `tx.c` decodes completion bytes using these masks, and `main.c` uses block/padding constants for descriptor setup and host interface configuration.

## Dependencies
- Relies on wlcore TX descriptor and rate-mask conventions in including files.
- Constants are tied to wl18xx firmware status and descriptor ABI.

## Integration Points
Used by TX completion, key spare-block handling, host interface bitmap setup, and rate mask generation. It bridges firmware completion encoding to mac80211 status reporting.

## Risks
- Incorrect status bit masks can mark failed packets as ACKed or free the wrong descriptor.
- Block-size changes affect memory accounting and SDIO padding.
- Wide-channel marker shares rate-mask namespace and must not collide with real rates.

## Test/Build Signals
- Compile signals come from `tx.c` and `main.c`.
- Runtime validation is stable TX throughput, correct completion accounting, and no descriptor leak/warning logs.
