# Research: sources/linux/drivers/misc/tps6594-pfsm.c

## Purpose
`tps6594-pfsm.c` exposes the PMIC Pre-configurable Finite State Machine for TPS6594-family and related PMICs. It provides a misc character device for register access and ioctls that trigger PMIC power-state transitions.

## Important APIs/Data Structures
`struct tps6594_pfsm` contains a `miscdevice`, parent regmap, and chip id. The file operations implement `read`, `write`, `llseek`, `unlocked_ioctl`, and compat ioctl. Supported ioctl commands include standby, low-power standby, update program, active state, MCU-only state, and retention state operations.

## Control Flow
Probe allocates private data, builds a miscdevice name from chip id and PMIC I2C address, copies the parent regmap/chip id, requests all named platform IRQs, stores driver data, and registers the miscdevice. Reads and writes iterate byte-by-byte across PMIC pages 0 and 1 up to `TPS6594_PMIC_MAX_POS`. Ioctl handling programs FSM trigger bits, sleep trigger bits, LP standby selection, retention trigger bits, and startup destination fields, with chip-specific restrictions for TPS65224/TPS652G1. Remove deregisters the miscdevice.

## Dependencies
The driver depends on the TPS6594 MFD parent, regmap, miscdevice, user-copy helpers, platform IRQ resources, and ioctl definitions from `<linux/tps6594_pfsm.h>`.

## Integration Points
The miscdevice is the user ABI for PFSM register access and power-state commands. Parent MFD data supplies `tps->regmap`, `tps->chip_id`, and `tps->reg`. Named platform IRQ resources are logged as PFSM events.

## Risks
Raw read/write access to two PMIC pages is powerful and can affect firmware update and PMIC state. The byte loop performs one regmap transaction per byte, so large accesses are slow and can partially complete before an error. Unsupported ioctls return `-ENOIOCTLCMD`; unsupported chip states also return that initial value. ISR IRQ lookup by name is repeated in interrupt context.

## Test/Build Signals
Build requires miscdevice, TPS6594 MFD, regmap, and PFSM UAPI headers. Runtime tests should confirm miscdevice naming, bounded reads/writes across `0x200` bytes, ioctl register bit effects for each supported chip id, user-copy failure handling, IRQ event logging, and miscdevice removal on driver unbind.
