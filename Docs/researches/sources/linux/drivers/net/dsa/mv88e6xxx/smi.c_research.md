# Research: sources/linux/drivers/net/dsa/mv88e6xxx/smi.c

## Purpose

This file implements System Management Interface access selection for mv88e6xxx switches. It supports direct single-chip addressing, dual direct addressing, and indirect multi-chip addressing over an MDIO bus.

## Important APIs and Data Structures

- `mv88e6xxx_smi_init()` selects a `struct mv88e6xxx_bus_ops` implementation and stores `chip->bus` and `chip->sw_addr`.
- Direct operations use `mdiobus_read_nested()` and `mdiobus_write_nested()`.
- Dual-direct operations offset the target device by `chip->sw_addr`.
- Indirect operations use `MV88E6XXX_SMI_CMD` and `MV88E6XXX_SMI_DATA` registers to access internal devices.
- `mv88e6xxx_smi_direct_wait()` polls a target bit with a 50 ms timeout and at least two attempts.

## Control Flow

Initialization chooses dual direct when `chip->info->dual_chip` is true, direct when `sw_addr == 0`, indirect when `chip->info->multi_chip` is true, and otherwise fails with `-EINVAL`. Indirect reads write a busy/read command, wait for the busy bit to clear, then read the data register. Indirect writes write the data register, issue a busy/write command, and wait for completion.

## Dependencies

The file depends on `chip.h` and `smi.h`, MDIO bus accessors, jiffies timing, `cpu_relax()`, and `usleep_range()`. It fills function pointers in `chip->smi_ops`, which are later consumed by generic mv88e6xxx bus read/write helpers.

## Integration Points

This is the low-level access layer used before higher-level register helpers can access port, global, PHY, and table registers. Probe code calls `mv88e6xxx_smi_init()` after discovering MDIO bus and switch address configuration.

## Risks

Choosing the wrong addressing mode prevents all register access. Indirect access assumes command register readiness on entry after initialization and after each operation. The direct wait helper returns `-ETIMEDOUT` if hardware remains busy, which can cascade into probe failures. MDIO nested locking must match the calling context.

## Test and Build Signals

Build with mv88e6xxx enabled verifies bus ops signatures. Runtime signals include successful switch probe under single-chip, multi-chip, and dual-chip address configurations, plus clean timeout-free indirect reads and writes.
