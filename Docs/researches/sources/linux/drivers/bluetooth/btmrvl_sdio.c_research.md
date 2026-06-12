# Research: sources/linux/drivers/bluetooth/btmrvl_sdio.c

## Purpose
Implements the Marvell Bluetooth-over-SDIO transport driver. The file owns SDIO register programming, firmware/helper download, interrupt handling, suspend/resume, and firmware dump capture, then connects those transport services to the generic Marvell Bluetooth core through `btmrvl_private`.

## Important APIs/data structures
- `struct btmrvl_sdio_card_reg` instances describe per-chip register layouts for 8688/87xx/8887/8897/89xx families.
- `struct btmrvl_sdio_device` tables bind firmware names, register maps, block sizes, and firmware-dump capability to SDIO IDs.
- `btmrvl_sdio_probe()` / `btmrvl_sdio_remove()` are the driver lifecycle entry points.
- `btmrvl_sdio_host_to_card()`, `btmrvl_sdio_card_to_host()`, and `btmrvl_sdio_process_int_status()` are the transport hooks exported into `priv->hw_*`.
- Firmware support is split across `btmrvl_sdio_download_helper()`, `btmrvl_sdio_download_fw_w_helper()`, `btmrvl_sdio_download_fw()`, and `btmrvl_sdio_verify_fw_download()`.
- Crash handling is implemented by `btmrvl_sdio_coredump()` plus `btmrvl_sdio_rdwr_firmware()`.
- PM and wake handling rely on `btmrvl_sdio_suspend()`, `btmrvl_sdio_resume()`, `btmrvl_wake_irq_bt()`, and `btmrvl_sdio_probe_of()`.

## Control flow
- Probe allocates `btmrvl_sdio_card`, selects chip-specific metadata from the SDIO ID table, enables the SDIO function/IRQ path via `btmrvl_sdio_register_dev()`, disables host interrupts, downloads firmware if needed, re-enables interrupts, parses optional DT wake settings, creates the Marvell core object with `btmrvl_add_card()`, installs transport callbacks, and registers the HCI device.
- TX uses `btmrvl_sdio_host_to_card()`: align or bounce-buffer the payload, claim the SDIO host, write a rounded block-sized transfer to `ioport`, then clear `tx_dnld_rdy` so interrupt completion can mark the next transmit window.
- RX starts in `btmrvl_sdio_interrupt()`, which reads or clears the card interrupt status depending on chip family, accumulates status into the global `sdio_ireg`, and defers protocol work to `btmrvl_interrupt()`. `btmrvl_sdio_process_int_status()` then converts upload interrupts into `btmrvl_sdio_card_to_host()` reads and download interrupts into `tx_dnld_rdy` state changes.
- Firmware download first checks whether the image is already active. If not, the driver either waits for another SDIO function to finish or becomes the downloader, optionally pushes a helper image, then streams firmware blocks while polling card-ready status and retrying helper-reported CRC failures.
- Suspend enables optional platform wake IRQs, asks the Marvell core to enter host-sleep, and keeps power only if host-sleep activation succeeds. Resume wakes firmware, clears host-sleep state, resumes the HCI device, and unwinds wake IRQ state.
- Coredump first logs SDIO registers, then walks firmware-exposed memory regions through the dump control registers, stores region contents in `mem_type_mapping_tbl`, and emits a combined devcoredump buffer.

## Dependencies
- Linux SDIO/MMC APIs: `sdio_enable_func`, `sdio_claim_irq`, `sdio_readb`, `sdio_readsb`, `sdio_writesb`, PM flags, and DT IRQ helpers.
- Bluetooth core APIs: `hci_recv_frame`, HCI packet typing, device suspend/resume, and Marvell-specific core callbacks such as `btmrvl_add_card`, `btmrvl_register_hdev`, `btmrvl_enable_hs`, `btmrvl_process_event`, and `btmrvl_check_evtpkt`.
- Firmware loader and devcoredump infrastructure via `request_firmware()` and `dev_coredumpv()`.

## Integration points
- Integrates upward with the Marvell common Bluetooth core by populating `priv->hw_host_to_card`, `priv->hw_wakeup_firmware`, and `priv->hw_process_int_status`.
- Integrates downward with chip variants through the SDIO ID table and the register-map objects defined in this file.
- Integrates with platform firmware/DT for wake IRQs using `marvell,sd8897-bt` and `marvell,sd8997-bt` compatible strings.
- Registers as an `sdio_driver` with PM ops and a `.coredump` callback in the embedded driver descriptor.

## Risks
- `sdio_ireg` and `user_rmmod` are file-global state, so correctness depends on assumptions about single-driver behavior and careful locking.
- Firmware download mixes polling loops, retry counters, and chip-specific helper semantics; a bad register value or malformed image can leave the card partially initialized.
- RX length validation is present, but misreported lengths still drive allocation and DMA reads before packet-type-specific parsing.
- Suspend/resume correctness depends on the Marvell core reaching host-sleep state; failure returns `-EBUSY` and can leave wake IRQ state in a partially toggled condition.
- Firmware dump uses per-region allocations sized by device-provided lengths, so a faulty controller can force large memory consumption.

## Test/build signals
- Build-time signals include the `MODULE_FIRMWARE(...)` declarations for Marvell helper/firmware blobs and the `module_init`/`module_exit` SDIO registration path.
- Runtime success signals include `FIRMWARE_READY`, successful `hci_register_dev()`, interrupt-driven RX/TX readiness, and PM paths that can set `MMC_PM_KEEP_POWER`.
- Runtime failure signals are explicit `BT_ERR` logs on firmware polling timeouts, invalid packet lengths, SDIO register access failures, helper CRC retries, and coredump transfer errors.
