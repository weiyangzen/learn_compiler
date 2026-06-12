# Research: sources/linux/drivers/net/wireless/mediatek/mt76/dma.h

## Purpose

This header defines mt76 DMA descriptor formats, descriptor bit masks, queue register access macros, WED/RRO constants, exported DMA function prototypes, and small inline helpers used by mt76 DMA code and chip drivers.

## Important APIs and Data Structures

- `struct mt76_desc` is the standard four-word DMA descriptor with buffer pointers, control, and info fields.
- `struct mt76_wed_rro_desc` and `struct mt76_rro_rxdmad_c` represent WED/RRO descriptor variants.
- `MT_DMA_CTL_*`, `MT_DMA_INFO_*`, `MT_DMA_TOKEN_ID`, `MT_DMA_MAGIC_*`, and RRO masks define descriptor bit layout.
- `Q_READ()` and `Q_WRITE()` abstract queue register access for normal MMIO, WED, or NPU configurations.
- `enum mt76_qsel`, `enum mt76_mcu_evt_type`, and `enum mt76_dma_wed_ind_reason` define queue/event/reorder reason values.
- Prototypes expose DMA RX poll, attach/cleanup, RX fill, and queue reset.
- `mt76_dma_reset_tx_queue()` wraps queue reset plus optional WED setup.
- `mt76_dma_should_drop_buf()` interprets descriptor drop conditions, including newer WED indication reasons.
- `mt76_priv()` retrieves the parent `struct mt76_dev` from a dummy netdevice private pointer.

## Control Flow

The header is mostly declarative. Compile-time config selects one of three register-access implementations: WED-aware, NPU-aware, or direct MMIO. Runtime queue flags decide whether `Q_READ()` and `Q_WRITE()` route through offload devices or hardware registers.

The inline drop helper first checks legacy TO_HOST/drop bits, then, for descriptors with the version bit set, refines drop handling based on WED indication reasons such as repeat, old packet, and PN check failure.

## Dependencies

This header depends on Linux bit macros, endian types, MMIO accessors, `offsetof`, optional `CONFIG_NET_MEDIATEK_SOC_WED`, optional `CONFIG_MT76_NPU`, WED device helpers, NPU/regmap helpers, and mt76 queue/device structures declared in `mt76.h`.

## Integration Points

- `dma.c` uses the descriptor definitions, register macros, and helper prototypes.
- Chip drivers rely on these constants when preparing or interpreting DMA descriptors.
- WED and NPU integrations depend on the conditional `Q_READ`/`Q_WRITE` paths.
- `mt76_dma_reset_tx_queue()` is available to higher-level reset logic that needs to reinitialize queue state and WED DMA setup together.

## Risks

- Conditional macros reference queue fields and optional integration state; mismatches between config symbols and available fields break builds.
- Descriptor bit definitions are hardware ABI and must remain synchronized with supported chips.
- `mt76_dma_should_drop_buf()` changes packet retention behavior based on descriptor version and WED indication reason; incorrect masks can drop valid frames or deliver invalid frames.
- NPU macro paths use RCU-protected pointers, so callers need compatible lifetime assumptions.

## Test/Build Signals

Build tests should cover plain MMIO, `CONFIG_NET_MEDIATEK_SOC_WED`, and `CONFIG_MT76_NPU` configurations. Runtime signals include correct queue register access, descriptor reset behavior, WED/RRO drop handling, RX token use, and successful DMA attach/cleanup through the function prototypes declared here.
