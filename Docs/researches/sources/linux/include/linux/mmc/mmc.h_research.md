# Research: sources/linux/include/linux/mmc/mmc.h

## Purpose
This header is the MMC protocol constant table. It defines command opcodes, status response bits, card states, command classes, CSD/EXT_CSD field indexes and values, switch modes, erase arguments, and small protocol helpers.

## Important APIs/data structures
- Command macros define standard MMC operations such as reset, operation condition, CID/CSD, select card, switch, ext CSD read, block read/write, erase, lock/unlock, app command, and command queue task operations.
- `mmc_op_multi()` identifies multi-block read/write opcodes.
- `mmc_op_tuning()` identifies tuning block commands.
- R1/R2/SPI status macros decode error, busy, current state, ready-for-data, app-command, and lock/write-protect conditions.
- `mmc_ready_for_data()` checks both ready bit and transfer state.
- CSD and EXT_CSD macros define register versions, field offsets, card types, bus widths, timing modes, power notification, boot/partition fields, secure erase/trim, BKOPS, command queue, and erase/discard arguments.

## Control flow
Core MMC command construction uses these constants to set `mmc_command::opcode`, arguments, and expected response semantics. Status polling uses R1 macros and `mmc_ready_for_data()` to determine whether busy operations have completed. EXT_CSD parsing indexes raw bytes with the field constants and records decoded data into `struct mmc_ext_csd`.

## Dependencies
The file only includes base Linux types. It is intentionally protocol-focused and independent from host/card implementation headers.

## Integration points
`core.h` supplies the request structures that carry these opcodes. `card.h` stores decoded EXT_CSD fields whose raw indexes are defined here. Host tuning, block erase/trim/discard, command queue, HPI, partition switching, power-off notification, and reset handling all use these constants.

## Risks
Changing numeric command or register constants would break protocol compatibility. Some values overlap by design across command classes or SPI/native responses, so callers must use the correct decoding path. Status readiness checks are card-quirk-sensitive; using only one status bit can mis-handle broken devices.

## Test/build signals
Compile users of eMMC, SPI MMC, CQE, HS200/HS400, erase/trim, partition, and BKOPS support. Runtime signals include card initialization, EXT_CSD parse, high-speed switching, tuning, block I/O, erase/secure trim/discard, command queue task execution, power notification, and status-polling timeout paths.
