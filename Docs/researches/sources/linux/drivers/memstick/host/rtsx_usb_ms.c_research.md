# Research: sources/linux/drivers/memstick/host/rtsx_usb_ms.c

## Purpose
`rtsx_usb_ms.c` implements a platform memstick host for the MemoryStick slot inside Realtek RTS5129/39-series USB card readers. It drives Realtek command registers over the common `rtsx_usb` transport, handles byte and DMA-like bulk transfers, manages runtime/system power, and polls for card changes.

## Important APIs and Data Structures
- `struct rtsx_usb_ms` stores the platform device, Realtek USB controller pointer, memstick host, current request, mutex/work items, poll work, clock settings, power mode, interface mode, eject flag, and suspend state.
- Power helpers: `ms_power_on()`, `ms_power_off()`, and package-specific pull-control enable/disable functions.
- Transfer helpers: `ms_transfer_data()` for long scatterlist transfers through USB bulk pipes and `ms_write_bytes()`/`ms_read_bytes()` for short ping-pong-buffer transfers.
- Request flow: `rtsx_usb_ms_request()`, `rtsx_usb_ms_handle_req()`, and `rtsx_usb_ms_issue_cmd()`.
- Host configuration: `rtsx_usb_ms_set_param()` handles MemoryStick power and serial/4-bit interface settings.
- PM and detection: system sleep callbacks, runtime suspend/resume callbacks, and `rtsx_usb_ms_poll_card()`.

## Control Flow
Platform probe obtains the parent `rtsx_ucr`, allocates a memstick host, initializes work items, assigns host callbacks, enables runtime PM, and registers the memstick host. Requests schedule `handle_req` work unless the device is ejecting. The work item gets a runtime PM reference, drains memstick requests via `memstick_next_req()`, serializes against the Realtek controller mutex, verifies exclusive card ownership, executes each command, and releases runtime PM.

Command execution chooses a long-data transfer for `req->long_data` or byte read/write helpers otherwise. For long data, it programs TPC, sector count for PRO cards, transfer config, DMA transfer count, data source, and transfer mode, sends the command, transfers the scatterlist over the USB bulk endpoint, then reads status. For short data, it uses the controller ping-pong buffer and validates `MS_TRANS_CFG`. When a card interrupt is requested, serial mode performs an explicit `GET_INT`, while parallel mode maps Realtek interrupt bits to memstick `int_reg` bits.

Power/interface configuration runs under runtime PM and the Realtek controller mutex. Power-on selects the MS function, enables clocks, pull controls, power rails, and output enable. Interface switching sets bus width, push timing, interrupt checking, and controller clock/SSC depth. Poll work reads and clears `CARD_INT_PEND` and calls `memstick_detect_change()` when MS changes are reported.

## Dependencies
- Realtek USB card-reader core APIs from `<linux/rtsx_usb.h>`.
- USB bulk pipes, platform device framework, runtime PM, delayed work, mutexes, and memstick host APIs.
- Memstick protocol constants for TPC values and interrupt bit mapping.

## Integration Points
- Built by `CONFIG_MEMSTICK_REALTEK_USB` as `rtsx_usb_ms.o`.
- Registers a `platform_driver` named `rtsx_usb_ms` with a matching platform device ID.
- Depends on the parent USB interface driver storing `struct rtsx_ucr` in the USB interface data.
- Advertises `MEMSTICK_CAP_PAR4` and provides `msh->request`/`msh->set_param`.
- Cooperates with the common Realtek controller through `rtsx_usb_card_exclusive_check()` so other card functions do not conflict.

## Risks
- Request handling uses workqueue context and shared Realtek controller mutex; slow USB transfers can block other functions.
- Runtime PM reference balancing is subtle around power-on/power-off, unconditional removal, and active transfers.
- Polling every 100 jiffies while powered can increase wakeups; missed pending bits depend on parent hardware behavior.
- Error handling clears controller state globally with `ms_clear_error()`, which can affect other functions if exclusivity is not enforced.
- Removal drains requests under `host_mutex`, while normal request handling primarily uses `ucr->dev_mutex`; lock coverage should be reviewed for races around `host->req`.

## Test and Build Signals
- Build target is `rtsx_usb_ms.o` when `MISC_RTSX_USB` and `MEMSTICK_REALTEK_USB` are enabled.
- Runtime signals include platform probe, `memstick_add_host()`, power-on, serial and 4-bit clock switches, successful byte and long transfers, and poll-triggered card detection.
- Validation should cover runtime suspend/resume, system suspend/resume, card removal during transfer, parent device unplug, PRO and legacy media, and USB transfer errors.
