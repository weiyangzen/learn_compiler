# Research: sources/linux/drivers/net/dsa/mv88e6xxx/smi.h

## Purpose

This header defines SMI command/data register constants and exposes the initialization and inline read/write dispatch helpers for mv88e6xxx MDIO register access.

## Important APIs and Data Structures

- `MV88E6XXX_SMI_CMD` and `MV88E6XXX_SMI_DATA` identify the indirect command and data registers.
- Command masks and opcodes encode clause 22 and clause 45 read/write operations.
- `mv88e6xxx_smi_init()` sets up selected SMI bus operations.
- `mv88e6xxx_smi_read()` and `mv88e6xxx_smi_write()` dispatch through `chip->smi_ops` when present, otherwise return `-EOPNOTSUPP`.

## Control Flow

The inline helpers guard against absent operation tables and absent function pointers before invoking the selected bus operation.

## Dependencies

The header includes `chip.h` for `struct mv88e6xxx_chip` and bus operation storage. It relies on standard kernel integer and error code definitions.

## Integration Points

Generic register access code uses the inline helpers after `mv88e6xxx_smi_init()` chooses direct or indirect access. `smi.c` implements the declared initialization function.

## Risks

Callers must not assume SMI access is available before initialization. Incorrect command bit definitions would break indirect addressing for all multi-chip configurations.

## Test and Build Signals

Compilation validates inline helper types. Runtime validation is successful switch probing and register access through all supported SMI addressing modes.
