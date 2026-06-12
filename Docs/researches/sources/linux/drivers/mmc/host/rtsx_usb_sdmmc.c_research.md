# Research: sources/linux/drivers/mmc/host/rtsx_usb_sdmmc.c

## Purpose
`rtsx_usb_sdmmc.c` implements the MMC host driver for Realtek USB card-reader SD/MMC slots. It maps MMC requests onto Realtek USB command packets, USB bulk transfers, endpoint-0 register accesses, card power sequencing, voltage/timing changes, and optional LED activity integration.

## Important APIs and Data Structures
- `struct rtsx_usb_sdmmc` stores the platform device, parent `struct rtsx_ucr`, `mmc_host`, active request, host mutex, clock/timing flags, removal/card-existence state, current power mode, over-current state, and optional LED work item.
- `rtsx_usb_sdmmc_ops` provides the MMC operations: request, set_ios, get_ro, get_cd, signal voltage switch, card_busy, and execute_tuning.
- `sd_send_cmd_get_rsp`, `sd_read_data`, `sd_write_data`, and `sd_rw_multi` build Realtek USB command sequences and read response buffers from `ucr->rsp_buf`.
- Pull-control helpers select LQFP48 or QFN24 register sequences for enabling/disabling SD pull-ups.
- Tuning helpers (`sd_change_phase`, `sd_tuning_phase`, `sd_tuning_rx`) scan phase points using tuning-block reads and choose the midpoint of the largest passing window.

## Control Flow
Probe obtains the parent USB reader context from the USB interface, allocates an MMC host, initializes capabilities and request limits, enables runtime PM, optionally registers an LED class device, and calls `mmc_add_host`.

`sdmmc_request` checks host removal, cached card-existence, and over-current state before locking the parent USB device mutex. It dispatches command-only requests through `sd_send_cmd_get_rsp`, 512-byte-aligned and multi-block requests through command plus `sd_rw_multi`, and other data requests through a temporary single-block buffer. It updates `bytes_xfered`, refreshes card-detect state on errors, clears `host->mrq`, and completes the request.

`sdmmc_set_ios` serializes power mode, bus width, timing, spread-spectrum depth, initial low-clock mode, and Realtek USB clock switching. Runtime suspend clears `MMC_CAP_NEEDS_POLL`; runtime resume restores polling and triggers detection if a card is present.

## Dependencies
The driver depends on `<linux/rtsx_usb.h>` for register access, USB command batching, response retrieval, DMA error clearing, card status, clock switching, LED control, and exclusive-card checks. It uses USB bulk pipes for long data movement, the MMC core for host/request/tuning semantics, scatter-gather helpers for single-block buffering, runtime PM, and optionally the LED class plus workqueues.

## Integration Points
- Platform binding is through the `"rtsx_usb_sdmmc"` platform device id under the parent Realtek USB reader.
- Parent integration uses `usb_get_intfdata(to_usb_interface(pdev->dev.parent))` to recover `struct rtsx_ucr`.
- MMC integration uses `devm_mmc_alloc_host`, `mmc_add_host`, `mmc_remove_host`, `mmc_detect_change`, and host callbacks in `rtsx_usb_sdmmc_ops`.
- Optional LED integration registers `host->led` with `default_trigger = mmc_hostname(mmc)` and uses a work item to call Realtek LED on/off helpers while holding the USB device mutex.

## Risks
- The driver caches `card_exist` and `ocp_stat` from `sdmmc_get_cd`; stale status can cause request rejection until the next detect update.
- Removal during an active request can race with request completion; the code uses `host_mutex` and marks `host_removal`, but USB transfers in flight still depend on parent teardown ordering.
- Ping-pong buffer reads handle odd byte counts with a separate single-register read; off-by-one mistakes would corrupt non-512-byte transfers.
- Voltage switching explicitly rejects 1.2 V and relies on the MMC core for busy checking while it stops forced clock toggling for 1.8 V.
- Tuning is skipped in DDR mode and uses fixed TX phase; poor hardware margins may only appear in SDR50/SDR104 paths.

## Test and Build Signals
- Build coverage requires the Realtek USB reader support, MMC core, USB core, and optionally LED class support when `RTSX_USB_USE_LEDS_CLASS` is enabled.
- Runtime signals include correct card-detect/write-protect reporting, over-current clearing after removal, command-only request success, aligned bulk reads/writes, odd-sized single-block transfers, voltage switching, SDR tuning, LED trigger behavior, and runtime suspend/resume polling transitions.
- Removal tests should exercise active `host->mrq` completion, LED work cancellation, and platform driver unbind while the USB parent remains present.
