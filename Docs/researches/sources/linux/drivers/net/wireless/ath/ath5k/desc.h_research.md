# Research: sources/linux/drivers/net/wireless/ath/ath5k/desc.h

## Purpose

This header defines the DMA-visible ath5k RX/TX descriptor layouts and bit masks. It documents the control and status words used by AR5210/AR5211 two-word TX descriptors, AR5212 four-word TX descriptors, common RX descriptors, TX status descriptors, RX status descriptors, PHY error codes, and generic descriptor flag values consumed by `desc.c` and `base.c`.

## Important APIs/Data Structures

- `struct ath5k_desc` is the outer DMA descriptor containing `ds_link`, `ds_data`, and a union of generation-specific TX or common RX descriptor bodies.
- `struct ath5k_hw_rx_ctl`, `struct ath5k_hw_rx_status`, and `struct ath5k_hw_all_rx_desc` define RX control/status storage.
- `struct ath5k_hw_2w_tx_ctl`, `struct ath5k_hw_4w_tx_ctl`, `struct ath5k_hw_tx_status`, `struct ath5k_hw_5210_tx_desc`, and `struct ath5k_hw_5212_tx_desc` define TX control/status storage.
- `enum ath5k_phy_error_code` names hardware PHY error values used by RX filtering and ANI.
- `AR5K_RXDESC_*` and `AR5K_TXDESC_*` flags are software-facing descriptor option bits translated into hardware fields by `desc.c`.

## Control Flow

- `base.c` allocates an array of `struct ath5k_desc` in coherent DMA memory and links descriptors through `ds_link` while pointing hardware at skb DMA addresses through `ds_data`.
- `desc.c` clears and fills the control substructures before handing descriptors to DMA, then later reads the status substructures after hardware marks them done.
- RX descriptors use common control/status struct shapes, but status bit meanings differ between 5210/5211 and 5212 masks.
- TX descriptors use the two-word or four-word control layout depending on `ah_version`, with AR5212 supporting additional retry and RTS/CTS fields.

## Dependencies

- This header assumes Linux integer types and packing/alignment attributes are available through including files.
- `ath5k.h` includes this header so `struct ath5k_hw` and base runtime code can reference `struct ath5k_desc`.
- `desc.c` depends on every mask and shift definition here for hardware field encoding and decoding.
- `base.c` and `debug.c` depend on the descriptor struct layout for DMA allocation, queue linking, and raw dumps.

## Integration Points

- Hardware DMA engines consume `struct ath5k_desc` directly, so this file is part of the hardware ABI.
- `desc.c` is the primary translator between these raw layouts and driver-level `struct ath5k_tx_status` / `struct ath5k_rx_status`.
- `base.c` uses `AR5K_TXDESC_NOACK`, `AR5K_TXDESC_RTSENA`, `AR5K_TXDESC_CTSENA`, `AR5K_TXDESC_INTREQ`, `AR5K_TXDESC_CLRDMASK`, and `AR5K_TXDESC_VEOL` when preparing data and beacon transmissions.
- `base.c` checks PHY error enum values such as OFDM/CCK restart when deciding whether to keep or reject a received frame.

## Risks

- The structures are `__packed __aligned(4)` DMA contracts; changing layout, alignment, field type, or union shape can break real hardware.
- Several masks have different meanings by generation, so code must select masks that match the descriptor callback generation.
- Comments identify known ambiguity in retry count naming and older RX timestamp width; tests on real hardware are needed before semantic changes.
- Bit masks that overlap, such as AR5212 PHY error code and key index fields, require context-sensitive parsing.
- Software descriptor flags are not the same as hardware field bits; bypassing `desc.c` translation would be error-prone.

## Test/Build Signals

- Build signal: any change should compile all users of `struct ath5k_desc` and masks in `desc.c`, `base.c`, and `debug.c`.
- Runtime signal: stable RX/TX DMA, correct descriptor completion, and valid debug descriptor dumps show that struct layout still matches hardware.
- Runtime signal: RX PHY/MIC/decrypt/CRC errors and TX retry/filter/FIFO errors should appear in statistics with plausible values.
- Failure signal: DMA hangs, impossible frame lengths, bad rates, or constant descriptor `-EINPROGRESS` results are strong indicators of descriptor layout or mask errors.
