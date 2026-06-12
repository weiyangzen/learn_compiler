# Research: sources/linux/drivers/mmc/core/mmc_ops.c

## Purpose
`mmc_ops.c` implements low-level MMC command transactions used by the card attach path, block layer, tuning code, background operations, sanitize, command queue toggling, SPI compatibility, and bus-width tests. It packages MMC commands into `mmc_command`, `mmc_request`, `mmc_data`, and scatterlists, then normalizes busy polling and status handling.

## Important APIs and Data Structures
- Exported helpers include `__mmc_send_status()`, `mmc_send_status()`, `mmc_get_ext_csd()`, `__mmc_poll_for_busy()`, `mmc_poll_for_busy()`, `mmc_prepare_busy_cmd()`, `mmc_switch()`, `mmc_send_tuning()`, `mmc_send_abort_tuning()`, `mmc_run_bkops()`, `mmc_cmdq_enable()`, `mmc_cmdq_disable()`, `mmc_sanitize()`, and `mmc_read_tuning()`.
- Internal state wrappers are `struct mmc_busy_data` and `struct mmc_op_cond_busy_data`.
- Static tuning patterns encode expected CMD21/CMD19 data for 4-bit and 8-bit bus modes.
- Busy operation classes use `enum mmc_busy_cmd` from `mmc_ops.h`.

## Control Flow
- Basic card commands build a `struct mmc_command` and call `mmc_wait_for_cmd()`: select/deselect card, set DSR, GO_IDLE, SEND_STATUS, SET_RELATIVE_ADDR, SPI OCR/CRC.
- `mmc_send_op_cond()` repeatedly issues CMD1 through `__mmc_poll_for_busy()` until native `MMC_CARD_BUSY` is set or SPI leaves idle state. For native probing with OCR zero, the callback preserves the returned OCR and high-capacity bit for repeated CMD1.
- Register reads use either native R2 commands (`mmc_send_cxd_native()`) or SPI ADTC reads (`mmc_spi_send_cxd()`), while EXT_CSD is read as a 512-byte data transfer through `mmc_send_adtc_data()`.
- `__mmc_switch()` sends CMD6, decides whether R1B hardware busy detection is suitable, optionally polls with `mmc_poll_for_busy()`, updates host timing, and checks switch status.
- Busy polling prefers host `card_busy()` when allowed, otherwise polls CMD13 and interprets status differently for CMD6, erase, HPI, extra single, and generic I/O waits.
- Tuning commands read and compare the returned tuning block; abort tuning sends CMD12 only for eMMC HS200 tuning.
- Bus-width testing writes and reads back inverted bus-test patterns for 4-bit or 8-bit modes.
- BKOPS and sanitize start long-running EXT_CSD operations and attempt HPI abort on timeout.
- CMDQ enable/disable is a CMD6 write to `EXT_CSD_CMDQ_MODE_EN`.

## Dependencies
- Depends on MMC core request submission (`mmc_wait_for_cmd()`, `mmc_wait_for_req()`), host/card capability helpers, retuning hold/release, scatterlist allocation, endian conversion, and EXT_CSD/MMC opcode constants.
- Includes `core.h`, `card.h`, `host.h`, and `mmc_ops.h`.
- Exported symbols are consumed by MMC attach, block, test, tuning, erase, and external MMC users.

## Integration Points
- `mmc.c` uses these helpers for attach, timing switches, power-off notification, sleep, cache flush, CMDQ, HPI, and EXT_CSD parsing.
- `mmc_test.c` and block paths use status, CMDQ, and request helpers to exercise or temporarily alter card behavior.
- Host drivers rely on `mmc_send_tuning()`, `mmc_send_abort_tuning()`, and `mmc_read_tuning()` as standard tuning transactions.

## Risks
- Busy detection is split between R1B, host `card_busy()`, CMD13 polling, and fixed delays; incorrect selection can create hangs or premature completion.
- `__mmc_switch()` changes host timing after CMD6; failure rollback must preserve old timing when status checks fail.
- SPI and native MMC response formats differ, and the file deliberately shares some ADTC helpers across both.
- Long operations such as sanitize and BKOPS can time out while the card remains in PRG state; HPI behavior is card-specific and quirk-sensitive.
- Tuning patterns and block sizes must exactly match the bus width, or valid hosts can fail tuning.

## Test and Build Signals
- Build requires MMC core command constants, scatterlist, export symbol, and host/card helper APIs.
- Runtime validation includes successful attach EXT_CSD reads, mode switches, bus-width tests, tuning execution, CMDQ toggles, sanitize/BKOPS operation, and SPI-card paths.
- Error-path signals include CMD6 timeout logs, HPI abort warnings, tuning compare failures, and "Card stuck being busy" messages from polling.
