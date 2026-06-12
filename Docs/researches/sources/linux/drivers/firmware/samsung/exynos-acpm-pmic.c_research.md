# Research: sources/linux/drivers/firmware/samsung/exynos-acpm-pmic.c

## Purpose
This file implements ACPM PMIC register access helpers. It provides single-register read/write/update operations and up to eight-byte bulk read/write operations through the Exynos ACPM mailbox protocol.

## Important APIs/Data Structures
Exported helper functions are `acpm_pmic_read_reg()`, `acpm_pmic_bulk_read()`, `acpm_pmic_write_reg()`, `acpm_pmic_bulk_write()`, and `acpm_pmic_update_reg()`. Command words encode PMIC type, register, channel, function, value, mask, return code, and packed bulk bytes. `enum exynos_acpm_pmic_func` defines firmware function IDs, and `acpm_pmic_linux_errmap` maps firmware return codes to Linux errno values.

## Control Flow
Each operation initializes a four-word command, configures `struct acpm_xfer` with the same buffer for TX and RX, calls `acpm_do_xfer()`, then interprets response word 1. Reads extract `ACPM_PMIC_VALUE`; bulk reads unpack response words 2 and 3. Writes, bulk writes, and updates return the mapped firmware status. Bulk operations validate that count does not exceed eight bytes before sending.

## Dependencies
The file depends on bitfield helpers, errno constants, ACPM transfer structures, ktime timestamps for some commands, and the core `acpm_do_xfer()` function.

## Integration Points
`exynos-acpm.c` installs these functions into `handle.ops.pmic_ops`. PMIC/regulator or board-specific drivers can call through the ACPM protocol handle to access PMIC registers mediated by firmware.

## Risks
The firmware return map only defines a few status values; unknown statuses become `-EIO`. Bulk packing is limited to eight bytes and split across two 32-bit words, so callers must segment larger transfers. Some command initializers include timestamps while bulk read/write do not, which must match firmware expectations. Register access is firmware-mediated, so bus errors appear only as ACPM response codes.

## Test/Build Signals
Build coverage comes through the ACPM composite object. Runtime signals include successful PMIC reads returning expected values, correct `-EINVAL` for oversized bulk requests, mapped `-EACCES` for inaccessible registers, and absence of ACPM transfer timeouts.
