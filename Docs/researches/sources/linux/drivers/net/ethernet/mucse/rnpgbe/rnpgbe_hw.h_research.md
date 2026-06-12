# Research: sources/linux/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_hw.h

## Purpose

`rnpgbe_hw.h` defines hardware register offsets and constants used by the Mucse `rnpgbe` driver.

## Important APIs/data structures

- `MUCSE_N500_FWPF_CTRL_BASE` and `MUCSE_N500_FWPF_SHM_BASE` are N500 mailbox control/shared-memory bases.
- `MUCSE_N210_FWPF_CTRL_BASE` and `MUCSE_N210_FWPF_SHM_BASE` are N210 mailbox control/shared-memory bases.
- `MUCSE_GBE_PFFW_MBX_CTRL_OFFSET` and `MUCSE_GBE_FWPF_MBX_MASK_OFFSET` define common PF-to-firmware mailbox control/mask offsets.
- `RNPGBE_DMA_AXI_EN` is the DMA AXI enable register touched during reset.
- `RNPGBE_MAX_QUEUES` sets the allocated multiqueue netdev queue count.

## Control flow

- This header contains constants only.
- `rnpgbe_chip.c` uses mailbox base constants during board initialization.
- `rnpgbe_main.c` uses `RNPGBE_MAX_QUEUES` during `alloc_etherdev_mq()`.
- `rnpgbe_reset_hw()` writes `RNPGBE_DMA_AXI_EN`.

## Dependencies

- Included by chip and main driver files.
- Values must match the hardware register map for each supported Mucse board.

## Integration points

- Connects board selection to concrete mailbox register windows.
- Defines the queue-count contract between netdev allocation and future Tx/Rx queue implementation.

## Risks

- Incorrect base offsets break all firmware mailbox communication.
- The maximum queue count is declared before the datapath is implemented, so future ring allocation must align with it.
- Constants are untyped macros, so accidental use with the wrong MMIO base is not prevented.

## Test/build signals

- Build coverage is simple include/prototype validation.
- Runtime probe is the main validation: mailbox sync/reset/MAC commands will fail quickly if these offsets are wrong.
