# Research: sources/linux/drivers/net/wireless/ti/wl1251/boot.c

## Purpose
This file implements WL1251 hardware boot: soft reset, PLL/restart initialization, NVS processing, firmware upload, firmware start, mailbox discovery, interrupt setup, event-mask setup, and final firmware readiness.

## Important APIs/Data Structures
- `wl1251_boot_target_enable_interrupts()` programs target interrupt mask and host interface config.
- `wl1251_boot_soft_reset()` performs self-clearing firmware reset and disables RX/TX/autocalibration.
- `wl1251_boot_init_seq()` programs clock/PLL/RF AFE registers using a reference-frequency LUT.
- `wl1251_boot_run_firmware()` releases ECPU halt, waits for init-complete interrupt, reads command/event mailbox addresses, switches partition, reads firmware version, enables interrupts, and configures event masks.
- `wl1251_boot_upload_firmware()` transfers firmware chunks into download memory with partition remapping.
- `wl1251_boot_upload_nvs()` parses NVS burst writes and uploads aligned NVS tables.
- `wl1251_boot()` orchestrates the full sequence.

## Control Flow
`wl1251_boot()` halts the embedded CPU, soft-resets the chip, loads NVS from EEPROM or host NVS, reads boot attributes from scratch registers, runs the PLL/init sequence, verifies the halt bit, uploads firmware, and starts firmware. Firmware upload parses the firmware data length from bytes 4-7, requires 4-byte alignment, switches to download partition, copies chunks through a DMA-safe temporary buffer, and writes the final partial chunk. Firmware run waits for `WL1251_ACX_INTR_INIT_COMPLETE`, ACKs it, discovers mailboxes, switches to work partition, reads firmware version, enables host/target interrupts, installs the event mask, and configures event mailbox pointers.

## Dependencies
This file depends on register definitions from `reg.h`, low-level IO and partition functions from `io.h`, optional SPI context from `spi.h`, event helpers from `event.h`, and ACX helpers from `acx.h`. It uses Linux allocation, delays, jiffies, and alignment helpers.

## Integration Points
- Called by the WL1251 core when powering/starting the device.
- Prepares `wl->cmd_box_addr`, `wl->event_box_addr`, `wl->mbox_ptr[]`, interrupt masks, and firmware version used by command/event paths.
- Calls `wl1251_event_unmask()` and `wl1251_event_mbox_config()` before runtime interrupts are processed.
- Uses `wl1251_acx_fw_version()` to populate `wl->fw_ver`.

## Risks
- Firmware and NVS formats are parsed manually; malformed lengths or missing NVS bounds checks can cause invalid reads/writes.
- Reference frequency from `SCR_PAD6` indexes the PLL LUT without a visible range check.
- Firmware chunk upload has careful partition-limit logic; off-by-one errors can write to the wrong target window.
- Several timeouts return `-1` or `-EIO`, so callers must normalize error handling.
- Boot depends on real hardware register behavior and timing; emulator-only testing is limited.

## Test/Build Signals
- Build verifies register/IO/event/ACX symbols.
- Runtime boot logs show soft reset, chip id, firmware chunk upload, mailbox addresses, firmware version, and event mask status.
- Hardware tests should cover EEPROM and host-NVS boot, different reference frequencies, firmware length alignment failure, init-complete timeout, and interrupt mask setup.
