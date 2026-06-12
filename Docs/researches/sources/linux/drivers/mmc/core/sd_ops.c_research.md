# Research: sources/linux/drivers/mmc/core/sd_ops.c

## Purpose
`sd_ops.c` implements SD protocol command helpers used by card attach/setup code. It wraps APP_CMD sequencing, ACMD polling, interface-condition probing, RCA assignment, SCR/SSR data reads, switch-function commands, and SDUC extended address selection.

## Important APIs/data structures
Key exported or shared helpers include `mmc_app_cmd()`, `mmc_app_set_bus_width()`, `mmc_send_app_op_cond()`, `mmc_send_ext_addr()`, `mmc_send_if_cond()`, `mmc_send_if_cond_pcie()`, `mmc_send_relative_addr()`, `mmc_app_send_scr()`, `mmc_sd_switch()`, and `mmc_app_sd_status()`. `struct sd_app_op_cond_busy_data` carries host/OCR/command state into the busy-poll callback for ACMD41.

## Control flow
Most helpers build `struct mmc_command`, optionally `struct mmc_request` and `struct mmc_data`, submit them through `mmc_wait_for_cmd()` or `mmc_wait_for_req()`, then translate command/data errors into errno values. `mmc_wait_for_app_cmd()` repeatedly sends CMD55 followed by the requested application command. `mmc_send_app_op_cond()` polls ACMD41 until the busy bit indicates initialization is complete. `mmc_send_if_cond_pcie()` optionally invokes the host's SD Express initialization callback when CMD8 response bits advertise PCIe support.

## Dependencies
The implementation depends on MMC core request submission, scatterlist setup, timeout helpers, SD/MMC command definitions, SPI response handling, and the local `mmc_ops.h` data-transfer helper. It also knows about UHS-II command preparation via `host->uhs2_sd_tran` and `host->uhs2_app_cmd`.

## Integration points
`sd.c`, `sd_uhs2.c`, and `sdio.c` use these helpers during card discovery and mode switching. `mmc_sd_switch()` is exported for SD switch-function users. UHS-II transport hooks reuse the same logical SD command helpers while later packetizing commands differently.

## Risks
APP_CMD retry behavior is special because CMD55 must precede every retry; using generic command retries would be wrong. SPI and native response layouts differ. DMA buffers are heap-allocated for SCR reads because stack DMA is unsafe. Incorrect CMD8/ACMD41 OCR bits can lead to failed voltage negotiation or SD Express handoff.

## Test/build signals
Compile `sd_ops.o` with SD, SDIO, SPI, and UHS-II options enabled. Runtime signals include successful CMD8/ACMD41 negotiation, correct RCA assignment, readable SCR/SSR, successful bus-width switching, and no initialization timeout messages.
