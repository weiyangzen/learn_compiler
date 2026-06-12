# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/sdio.c

## Purpose
`sdio.c` implements the brcmfmac SDIO bus backend. It handles SDIO chip attach, firmware/NVRAM download, clock and sleep control, SDPCM frame parsing/packing, data/control TX and RX, glomming, flow control, watchdog/DPC scheduling, interrupts, debugfs diagnostics, WoWLAN hooks, reset/remove, and coredump memory reads.

## Important APIs/Data Structures
- `struct brcmf_sdio` is the private runtime bus state: SDIO device, chip/core info, host interrupt mask, TX queue, SDPCM sequence numbers, RX header/current read state, glom queues, control frame buffers, wait queues, workqueue, watchdog timer/thread, clock/sleep flags, counters, debug console state, and alignment settings.
- `struct brcmf_sdio_hdrinfo` captures parsed SDPCM frame metadata: sequence, channel, length, next-frame hint, data offset, last-frame flag, and tail padding.
- `struct brcmf_sdio_count` stores diagnostic counters exposed through debugfs.
- `sdpcm_shared`/`sdpcm_shared_le`, `rte_console`, and trap/assert structures support firmware diagnostics under `DEBUG`.
- `brcmf_sdio_bus_ops` exposes `.stop`, `.preinit`, `.txdata`, `.txctl`, `.rxctl`, `.gettxq`, `.wowl_config`, `.get_ramsize`, `.get_memdump`, `.get_blob`, `.debugfs_create`, `.reset`, and `.remove`.

## Control Flow
Probe starts in `brcmf_sdio_probe()`: allocate `struct brcmf_sdio`, create an ordered workqueue, attach to the chip with `brcmf_sdio_probe_attach()`, initialize locks/wait queues/timer/watchdog, set SDPCM header/block state, disable F2, initialize clock state, prepare a firmware request, and start asynchronous firmware loading.

`brcmf_sdio_firmware_callback()` downloads firmware and NVRAM, starts the watchdog, enables clocks and SDIO function 2, writes the SDPCM protocol version, configures host interrupt masks and chip-specific watermarks, initializes save/restore if supported, assigns bus ops, moves the SDIOD state to data, registers interrupts, then calls `brcmf_alloc()` and `brcmf_attach()`.

Runtime work is centered on `brcmf_sdio_isr()`, `brcmf_sdio_trigger_dpc()`, `brcmf_sdio_dataworker()`, and `brcmf_sdio_dpc()`. Interrupts or control/TX requests schedule the ordered workqueue. The DPC wakes the bus, reads interrupt status/mailbox data, drains RX frames up to bounds, sends queued data frames and pending control frames, applies flow control, and manages clock idling.

RX parses SDPCM hardware/software headers in `brcmf_sdio_hdparse()`, then `brcmf_sdio_readframes()` routes control frames to `brcmf_sdio_read_control()`, event frames to `brcmf_rx_event()`, data frames to `brcmf_rx_frame()`, and glom descriptors/superframes through `brcmf_sdio_rxglom()`. TX data queues through `brcmf_sdio_bus_txdata()`, dequeues in `brcmf_sdio_sendfromq()`, and packs frames in `brcmf_sdio_txpkt()`/`brcmf_sdio_hdpack()`; control TX uses `brcmf_sdio_bus_txctl()` and waits for DPC completion.

## Dependencies
The file depends on Linux SDIO/MMC, skbuff, workqueue, timer, kthread, waitqueue, scatter-gather, firmware, debugfs, and PM APIs. Internal dependencies come through `sdio.h`, firmware helpers, chip/core code, BCDC protocol flow control, bus/core interfaces, and brcmf debug/logging.

## Integration Points
- Provides the SDIO implementation of `struct brcmf_bus_ops` and uses `BRCMF_PROTO_BCDC`.
- Calls `brcmf_sdiod_*` accessors and interrupt registration from the lower SDIOD layer declared in `sdio.h`.
- Connects with common brcmfmac through `brcmf_alloc()`, `brcmf_attach()`, `brcmf_detach()`, `brcmf_free()`, `brcmf_rx_frame()`, `brcmf_rx_event()`, and BCDC TX flowblock handling.
- Firmware loading uses `brcmf_fw_get_firmwares()` and exposes optional CLM blob through `.get_blob`.

## Risks
- SDPCM sequence, next-frame, checksum, channel, and glom parsing are strict; malformed firmware or bus corruption can trigger retransmit/abort paths.
- Clock/KSO/save-restore handling is chip-specific and timing-sensitive, especially for 43012 and ULP devices.
- DPC, watchdog, ISR, control waits, and freezer state interact across workqueue, timer, kthread, and SDIO host locking.
- TX queue flow control depends on firmware credits and queue thresholds; mistakes can starve control frames or overflow data queues.
- Cleanup must unwind async firmware failures, interrupts, workqueue, watchdog thread, chip state, firmware blobs, and buffers without racing DPC.

## Test/Build Signals
- Build requires SDIO/MMC and brcmfmac BCDC support plus chip/firmware definitions for the mapped devices.
- Runtime success is indicated by firmware download success, F2 enable success, interrupt registration, SDIOD state transition to `BRCMF_SDIOD_DATA`, and successful `brcmf_attach()`.
- Useful diagnostics include debugfs `counters` and `forensics` under `DEBUG`, watchdog console polling, mailbox protocol version logs, and error logs from RX/TX abort, header parse, F2 enable, firmware death, or clock timeouts.
