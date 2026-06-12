# Research: sources/linux/drivers/mmc/core/sd_ops.h

## Purpose
`sd_ops.h` declares internal SD command-operation helpers used by SD, SDIO combo, and UHS-II card initialization paths.

## Important APIs/data structures
The header exposes APP command helpers (`mmc_app_cmd()`, `mmc_app_set_bus_width()`, `mmc_app_send_scr()`, `mmc_app_sd_status()`), discovery helpers (`mmc_send_app_op_cond()`, `mmc_send_if_cond()`, `mmc_send_if_cond_pcie()`, `mmc_send_relative_addr()`), SDUC addressing (`mmc_send_ext_addr()`), and UHS-II packet preparation (`mmc_uhs2_prepare_cmd()`). It forward-declares `struct mmc_card`, `struct mmc_host`, and `struct mmc_request`.

## Control flow
The header contains no runtime logic, but it defines the call surface for sequencing card discovery and mode setup. The UHS-II preparation declaration is especially important because normal SD command helpers can be reused while UHS-II is active.

## Dependencies
It includes `<linux/types.h>` and relies on MMC/SD command structures being defined by including C files. The `mmc_request` forward declaration couples the header to request-level UHS-II preparation.

## Integration points
Consumers include `sd.c`, `sdio.c`, `sd_uhs2.c`, and command helper implementations. The header bridges legacy SD operation code and UHS-II request packetization.

## Risks
Prototype drift here produces broad core build failures. Semantics are not documented in the header, so callers must know which helpers require a selected card, a claimed host, heap-backed buffers, or preexisting app-command context.

## Test/build signals
Build signals are C compile/link coverage of SD, SDIO, and UHS-II objects. Runtime confidence comes indirectly from successful card attach and mode-switch flows using these declarations.
