# Research: sources/linux/drivers/media/pci/saa7164/saa7164-fw.c

## Purpose
This file loads SAA7164 firmware and optional second-stage bootloader images into device memory through MMIO handshakes. It decides whether firmware is already running, validates disk firmware size/version, downloads image blocks, and marks `dev->firmwareloaded`.

## Important APIs/data structures
- `saa7164_downloadfirmware()` is the exported firmware-loader entry point used by probe.
- `saa7164_downloadimage()` copies an image into the device-side download window in block-sized chunks and coordinates ready/ack flags.
- `saa7164_dl_wait_ack()` and `saa7164_dl_wait_clr()` poll firmware handshake registers.
- `struct fw_header` describes firmware file sections: `firmwaresize`, `bslsize`, `reserved`, and `version`.
- Firmware names and expected sizes are selected by board chip revision: rev2 uses `v4l-saa7164-1.0.2-3.fw`; rev3 uses `NXP7164-2010-03-10.1.fw`.

## Control flow
The loader reads current firmware version. If version is zero, it first polls bootloader and second-stage status registers to determine whether onboard firmware is searching, loading, booting, corrupt, missing, or hung. If still not running, it requests the expected firmware file, checks the exact size, parses headers, determines whether a second bootloader is present, compares bootloader versions, optionally downloads the bootloader to the primary window, then downloads firmware to either the second-stage or primary download window. `saa7164_downloadimage()` writes start flags, waits for acknowledgements, copies chunks to MMIO, signals data-ready, waits for device acceptance, and checks boot/error flags.

## Dependencies
The file depends on `linux/firmware.h`, MMIO macros and register definitions from `saa7164-reg.h`, board chip revision data from `saa7164-cards.c`, and firmware status helpers from `saa7164-core.c`. It uses sleep-based polling and `request_firmware()`.

## Integration points
`saa7164-core.c` calls `saa7164_downloadfirmware()` early in probe before descriptors, bus setup, I2C adapters, and media devices are registered. Successful loading enables later `saa7164_get_descriptors()`, command bus setup, firmware API calls, and feature registration.

## Risks
Expected firmware sizes are hardcoded, so packaging mismatch or newer firmware revisions fail. The code allocates a fixed 4 MiB staging buffer and rejects larger images. Comments flag a possible bounds overrun with old firmware layouts. Timeout counters subtract 10 while sleeping 100 ms in ack helpers, making nominal timeout behavior nonobvious. Some errors map to `-ENOMEM` even when they are firmware, I/O, or validation failures.

## Test/build signals
Build requires firmware loader support. Runtime success logs include "firmware read", header fields, "Image downloaded, booting", "Image booted successfully", and `dev->firmwareloaded = 1`. Negative signals include "file not found", "firmware incorrect size", "image corrupt", "device memory corrupt", "FW did not boot", and "firmware hung". Probe should continue to descriptor and bus setup only after successful firmware startup.
