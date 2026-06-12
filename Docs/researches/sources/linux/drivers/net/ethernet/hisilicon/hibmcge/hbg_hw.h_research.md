# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_hw.h

## Purpose
Declares the HIBMCGE hardware access API and defines inline/MMIO helper macros for reading, writing, and modifying registers and bitfields.

## Important APIs/Data Structures
Macros include `hbg_reg_read`, `hbg_reg_read64`, `hbg_reg_write`, `hbg_reg_write64`, `hbg_reg_read_field`, `hbg_field_modify`, and `hbg_reg_write_field`. Function declarations cover hardware init, link adjustment, IRQ control, MTU/MAC/filter/pause configuration, FIFO usage, TX descriptor submission, RX buffer submission, and pause MAC address programming.

## Control Flow
Macro flow is simple MMIO read/modify/write: field reads apply `FIELD_GET`, field modifications mask and `FIELD_PREP`, and write-field helpers read a register, modify a field, and write it back.

## Dependencies
Depends on `hbg_common.h`, kernel MMIO accessors, and bitfield macros.

## Integration Points
Included by almost all HIBMCGE implementation files that need register access or hardware control.

## Risks
Read-modify-write helpers are not locked; concurrent updates to the same register fields can race if called from multiple contexts. The macros assume 32-bit register operations except explicit 64-bit helpers.

## Test/Build Signals
Compiler coverage validates type visibility. Runtime signals include stable register programming across init, IRQ, MDIO, TX/RX, ethtool, and debugfs paths.
