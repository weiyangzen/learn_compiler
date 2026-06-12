# Research: sources/linux/drivers/mmc/core/core.c

## Purpose
Implements the central MMC core: request submission/completion, host claiming, command retry, CQE support, timeout calculation, bus power and signal configuration, card detection/rescan, erase/discard helpers, reset handling, and subsystem init/exit.

## Important APIs/Data Structures
- Request APIs include `mmc_start_request()`, `mmc_request_done()`, `mmc_wait_for_req()`, `mmc_wait_for_cmd()`, and CQE variants.
- Host arbitration uses `__mmc_claim_host()`, `mmc_release_host()`, `mmc_get_card()`, and `mmc_put_card()`.
- Bus management uses `mmc_attach_bus()`, `mmc_detach_bus()`, `mmc_rescan()`, `mmc_start_host()`, and `mmc_stop_host()`.
- Media operations include `mmc_set_data_timeout()`, `mmc_erase()`, `mmc_card_can_*()` helpers, `mmc_set_blocklen()`, `mmc_hw_reset()`, and `mmc_sw_reset()`.
- `use_spi_crc` is a module parameter controlling SPI data CRC behavior.

## Control Flow
Subsystem init registers the MMC bus, host class, and SDIO bus. Host drivers call `mmc_add_host()` in `host.c`, which starts detection. `mmc_rescan()` verifies existing cards or tries SD UHS-II, SDIO, SD, then MMC attach at descending init frequencies. Requests are prepared, retuning is handled, host ops submit them, completion callbacks set errors/retry state and wake waiters, and synchronous callers retry as needed. Power and signal helpers update `host->ios` then call `host->ops->set_ios()`. Erase/discard code validates card capabilities, computes timeouts, sends start/end/erase commands, and polls busy when required.

## Dependencies
Uses workqueues, completions, PM runtime/wakeup, LED triggers, tracepoints, fault injection, OF, MMC/SD/SDIO operation helpers, pwrseq, slot GPIO, private bus/card/host headers, and public MMC host/card structures.

## Integration Points
Host-controller drivers consume exported request, detect, erase, reset, and host-claim APIs. Protocol attach files provide `mmc_attach_mmc()`, `mmc_attach_sd()`, `mmc_attach_sdio()`, and UHS-II attach. `block.c` relies on request, erase, cache, and reset helpers.

## Risks
This file coordinates concurrency-sensitive paths: host claiming, runtime PM, rescan work, request completion, retuning, and card removal. Missing `mmc_retune_release()` or incorrect completion handling can deadlock or stall I/O. Erase timeout math must respect SD/MMC differences and host busy-timeout limits. Card detection must avoid racing slow removal, non-removable initialization, and system suspend.

## Test/Build Signals
Build should link into `mmc_core` and export the request/detect/erase symbols used by host and block drivers. Runtime signals include host registration leading to card detection, successful command retries, stable suspend/resume and removal, correct erase/discard behavior, CQE recovery under errors, tracepoint events, and debug/fault-injection paths when configured.
