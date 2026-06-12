# Research: sources/linux/drivers/mmc/host/sunplus-mmc.c

## Purpose

`sunplus-mmc.c` implements the platform MMC/SD/SDIO host driver for the Sunplus SP7021 controller. It binds the controller to the Linux MMC core, programs Sunplus-specific command, response, DMA, PIO, bus clock, bus width, reset, and timing registers, and provides an execute-tuning callback for high-speed sampling delay selection.

## Important APIs and Data Structures

- `struct spmmc_host` stores the MMIO base, clock/reset handles, `mmc_host`, active `mmc_request`, IRQ number, DMA-vs-PIO mode, DMA interrupt threshold, and tuning state.
- `struct spmmc_tuning_info` tracks whether tuning is enabled/needed and caches/increments read/write command, data, response, CRC, and clock delay fields.
- `spmmc_ops` exposes `.request`, `.set_ios`, `.get_cd`, and `.execute_tuning` to the MMC core.
- `spmmc_prepare_cmd()`, `spmmc_prepare_data()`, `spmmc_trigger_transaction()`, and `spmmc_finish_request()` are the main request helpers.
- `spmmc_wait_finish()` and `spmmc_wait_sdstatus()` poll hardware completion/status bits with bounded timeouts.
- `spmmc_of_table` matches `sunplus,sp7021-mmc`; `spmmc_driver` is the platform driver.

## Control Flow

Probe allocates a managed `mmc_host`, maps controller registers, gets the clock and reset control, registers a threaded shared IRQ, enables the clock, parses the MMC OF binding, configures host limits, initializes the controller, selects SD/MMC mode, enables runtime PM, and calls `mmc_add_host()`.

Requests enter `spmmc_request()`. The command buffer and response mode are programmed first. R2 responses are handled as a special polled path because the driver manually reads the 136-bit response. Requests with data call `spmmc_prepare_data()`, which programs block count/size, DMA source/destination, optional scatter-gather DMA sector registers, or PIO mode. PIO transfers synchronously loop through the scatterlist with `sg_mapping_iter` and poll FIFO-ready bits. DMA requests either poll for finish or, for transfers above `dma_int_threshold`, enable the controller completion interrupt and finish in the threaded IRQ.

Completion unmaps DMA, reads the response, checks error bits, optionally sends a manual stop command, clears the active request, and calls `mmc_request_done()`. Error handling resets the controller, maps status bits to `-ETIMEDOUT` or `-EILSEQ`, adjusts tuning delay candidates, and clears transferred bytes. `spmmc_set_ios()` updates clock divider, timing mode, DDR/high-speed bits, bus width, and SD/MMC mode. Tuning tries read response/data/CRC delays and chooses a working delay.

## Dependencies

- Linux MMC core, host, SDIO, slot GPIO, regulator, and tuning helpers.
- Platform device, OF matching, devm resource mapping, clocks, reset controls, IRQs, runtime PM, DMA mapping, scatterlists, bitfield helpers, and polling helpers.
- Sunplus hardware register definitions local to this source.

## Integration Points

- Device tree compatible string `sunplus,sp7021-mmc` selects this driver.
- `mmc_of_parse()` supplies common MMC capabilities, GPIO card detect, regulators, and frequency limits.
- Card detection delegates to `mmc_gpio_get_cd()` when a CD GPIO exists.
- Runtime PM only gates the controller clock; full controller state is established during probe and refreshed by request/reset paths.
- The threaded IRQ is only used for large DMA transfers where the driver enabled `SPMMC_SDINT_SDCMPEN`.

## Risks

- DMA supports at most eight mapped segments and writes each segment into fixed sector registers; larger or invalid DMA maps fail the request with `-EINVAL`.
- `spmmc_prepare_data()` can set `data->error` before command issue, but the surrounding request path still proceeds unless later completion observes the error path.
- Tuning currently stops after the first successful delay bit, so `spmmc_find_best_delay()` rarely sees a wide candidate window.
- Error recovery depends on a documented software reset workaround that first toggles DMA idle/reset state.
- PIO assumes 4-byte transfers through the data registers and can misbehave if scatterlist lengths are not naturally aligned to that access pattern.

## Test and Build Signals

- Build requires `CONFIG_MMC`, platform/OF support, clock/reset APIs, and the Sunplus compatible entry.
- Probe failures are visible through `dev_err_probe()` for clock/reset/clock-enable failures and normal `mmc_add_host()` errors.
- Runtime testing should cover no-card detection, 1/4/8-bit bus widths, legacy and high-speed timing changes, R2 commands, PIO read/write fallback, DMA with 1-8 segments, large DMA interrupt completion, stop command handling, tuning, runtime suspend/resume, and controller reset after CRC/timeout errors.

