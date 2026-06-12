# Research: sources/linux/drivers/net/ethernet/renesas/rtsn.h

## Purpose
This header defines the Renesas Ethernet-TSN register map, bit fields, descriptor constants, operation modes, ring sizes, buffer sizing, and packed descriptor layouts used by `rtsn.c`. It is the file-level hardware contract for programming the RTSN AXIBMI, TSNMHD, RMSO, and RMRO blocks.

## Important APIs/Data Structures
`enum rtsn_reg` lists MMIO register offsets grouped by base block macros `AXIBMI`, `TSNMHD`, `RMSO`, and `RMRO`. Bit macros define reset completion, descriptor table loading, interrupt enable/status bits, MHD TX/RX setup, RMAC PHY interface and speed fields, MDIO access fields, and GPIO data-mode bits.

`enum rtsn_mode` defines the hardware operation states used by the driver: disabled, config, and operation. Descriptor-related enums define RX/TX size and control bits, descriptor type/status values such as `DT_FEMPTY`, `DT_FSINGLE`, `DT_LINK`, and `DT_EOS`, and the descriptor interrupt-enable bit `D_DIE`.

The packed hardware descriptor structures are `struct rtsn_desc`, `struct rtsn_ts_desc`, `struct rtsn_ext_desc`, and `struct rtsn_ext_ts_desc`. The extended timestamp descriptor adds `info1`, nanoseconds, and seconds fields for RX timestamp delivery.

## Control Flow
The header has no executable control flow. Its definitions are consumed by `rtsn.c` during reset, mode changes, descriptor BAT setup, TX/RX ring formatting, MDIO access, RMAC configuration, IRQ handling, TX descriptor submission, RX descriptor consumption, and timestamp extraction.

## Dependencies
The header only includes `<linux/types.h>` and relies on standard kernel bit macros being visible through the including translation unit. Its structures use Linux fixed-width and endian-tagged types such as `__le16`, `__le32`, `__le64`, and `__u8`.

## Integration Points
The header is included by the RTSN implementation file and is tightly coupled to register programming sequences there. `TX_CHAIN_SIZE`, `RX_CHAIN_SIZE`, `TX_CHAIN_IDX`, `RX_CHAIN_IDX`, `PKT_BUF_SZ`, and `RTSN_ALIGN` directly determine the allocation and runtime behavior of the netdev rings.

## Risks
Register offsets and bit masks are hardware ABI. Any incorrect value can make probe, reset, MDIO, link setup, or DMA fail silently or time out. Descriptor structures are packed and endian annotated; changing layout or field width would break DMA compatibility. The enum contains a duplicate `MLVC` register entry, which compiles to the same value but is a maintenance hazard when adding or reviewing register definitions.

## Test/Build Signals
Build signals are successful compilation of `rtsn.c` with these offsets and descriptor layouts. Runtime validation comes indirectly from hardware reset completion, successful descriptor table load polling, MDIO transactions completing through `MPSM`, RX/TX descriptors being interpreted correctly, and RX timestamps producing plausible seconds/nanoseconds values.
