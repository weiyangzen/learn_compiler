# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_base.h

## Purpose
This header declares base `igc` hardware helpers and defines advanced Tx/Rx descriptor layouts and descriptor/register field constants shared by base hardware and ring code. It is the local contract for I225/I226 base descriptor programming.

## Important APIs/Data Structures
Declared functions are `igc_rx_fifo_flush_base`, `igc_power_down_phy_copper_base`, `igc_is_device_id_i225`, and `igc_is_device_id_i226`. Descriptor definitions include `union igc_adv_tx_desc`, `struct igc_adv_tx_context_desc`, and `union igc_adv_rx_desc`. Important constants include timestamp descriptor selector bits, advanced Tx descriptor type/command bits, payload length mask/shift, `IGC_RAR_ENTRIES`, and SRRCTL buffer-size/desctype field helpers.

## Control Flow
The header has no executable flow. Its declarations let other driver files call base hardware helpers, while its descriptor definitions control how Tx/Rx rings are interpreted and programmed by inline macros in `igc.h` and implementation files.

## Dependencies
The function declarations require `struct igc_hw` from the hardware layer. The descriptor and bitfield macros rely on kernel integer types, endian types, and `GENMASK`/`FIELD_PREP` availability through includers. `igc_base.c` includes this file directly and provides the declared functions.

## Integration Points
`igc_base.c` implements the helper declarations. `igc.h` uses these descriptor types in ring descriptor access macros. Tx, Rx, PTP, and XDP code rely on the descriptor layout and timestamp bits to map packets, offloads, and hardware timestamps correctly.

## Risks
Descriptor structure layout must match the hardware ABI. Timestamp selector constants and context descriptor fields are especially important for PTP and launch-time features. SRRCTL field helpers encode sizes in hardware units; using byte counts that are not aligned to those units can program unexpected buffer sizes. The header guard closing comment has a minor naming typo, but the guard macro itself is consistent.

## Test/Build Signals
Build signals include all `igc` files compiling with the descriptor types and function declarations. Runtime signals include Tx/Rx descriptor processing, VLAN/TSO/checksum offloads, PTP Tx timestamp register selection, Rx buffer configuration, and base helper calls during reset/shutdown.
