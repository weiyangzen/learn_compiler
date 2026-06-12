# Research: sources/linux/drivers/scsi/esas2r/esas2r_flash.c

## Purpose

`esas2r_flash.c` implements flash, firmware-image, flash-script, and NVRAM handling for the adapter. It validates firmware image containers, writes and verifies boot/MAC/EFI/config flash components, reads flash revision and image type, services flash-script ioctls, and manages cached/default SAS NVRAM contents.

## Important APIs/Data Structures

- `default_sas_nvram` provides fallback NVRAM settings, including signature, wait behavior, heartbeat/single-bus options, SAS address prefix, PHY speed/mux defaults, sorting, and power management fields.
- Checksum helpers `esas2r_calc_byte_xor_cksum()` and `esas2r_calc_byte_cksum()` support NVRAM and flash write validation.
- `build_flash_msg()` creates VDA flash requests from `struct esas2r_flash_context` and optionally builds an S/G list.
- `fw_download_proc()` is the main multi-step firmware download state machine for erase/write/read-verify across BIOS, MAC, EFI, and CFG components.
- `verify_fi()`, `chk_boot()`, `chk_cfg()`, and `calc_fi_checksum()` validate flash image format, component ordering, component lengths, image signatures, adapter type, and checksum.
- `esas2r_process_fs_ioctl()` maps flash-script commands to VDA flash functions and starts request processing for read/write/commit/cancel flows.
- `esas2r_read_flash_block()`, `esas2r_read_flash_rev()`, `esas2r_print_flash_rev()`, and `esas2r_read_image_type()` read flash directly through the data window after firmware-granted flash access.
- `esas2r_nvram_read_direct()`, `esas2r_nvram_write()`, `esas2r_nvram_validate()`, `esas2r_nvram_set_defaults()`, and `esas2r_nvram_get_defaults()` own cached and physical NVRAM handling.
- `esas2r_fm_api()` is the firmware-management entry point for image download and upload-size reporting.

## Control Flow

Flash image download starts in `esas2r_fm_api()` with `AF_FLASH_LOCK` acquisition, image version/action checks, adapter-type validation, image verification, BIOS/EFI fixups, checksum recomputation, heartbeat disablement, and initialization of `flash_context`. It then calls `load_image()`, which builds the first VDA flash request. Completions run through `esas2r_fmapi_callback()` and `fw_download_proc()`: `BEGINW` may transition to `WRITE`, `WRITE` transitions to `COMMIT`, and readback requests compare flash contents against the submitted image. On success it updates flash revision/image type and clears the flash lock; on failure it marks the component and image status.

Flash-script ioctl control validates version, command, adapter type, driver version, degraded mode, and data length, then builds a direct flash request. Direct flash reads acquire firmware flash access with a doorbell handshake, map the correct serial or parallel flash window, read byte by byte, and release access.

NVRAM reads directly read flash and validate signature/checksum/version. NVRAM writes validate SAS address format and version, clamp spin-up delay, update checksum, disable heartbeat, and issue a `BEGINW` request whose callback advances through `WRITE` and `COMMIT`.

## Dependencies

The file depends on `esas2r.h` for adapter flags, request builders, S/G helpers, register access, heartbeat control, flash constants, VDA structures, wait/semaphore fields, and logging. It depends on request completion in `esas2r_int.c` to run interrupt callbacks and on request submission/S/G building in `esas2r_io.c`.

## Integration Points

- Initialization calls NVRAM and flash-revision routines to populate adapter state before normal operation.
- Sysfs/ioctl paths outside this file can enter through `esas2r_fm_api()` and `esas2r_process_fs_ioctl()`.
- `AF_FLASHING` and `AF_FLASH_LOCK` interact with request deferral and reset behavior in I/O and interrupt paths.
- Direct flash access uses the same register and data window mapping infrastructure as memory reads.
- NVRAM fields affect discovery timing, heartbeat enablement, PCI/PHY behavior, and target sorting through adapter state.

## Risks

- Firmware download is destructive and multi-phase. Any callback loss, bad state transition, or missed heartbeat restoration can leave flash partially updated or the adapter unavailable.
- `verify_fi()` assumes component headers are ordered by image type and that `fi->length` precisely equals the sum of component lengths plus header size.
- Direct flash access disables chip interrupts while waiting on doorbells. Timeout handling must always restore interrupts for `DRBL_FLASH_REQ`.
- Several flash reads parse variable-length data backward from buffers; malformed flash metadata can cause invalid size arithmetic if bounds checks are incomplete.
- NVRAM writes mutate checksum in-place and copy into the cached adapter buffer before firmware completion, so failure paths must be understood by callers.
- Degraded mode blocks most flash/NVRAM operations; callers must present meaningful failure status instead of retrying indefinitely.

## Test/Build Signals

There are no self-tests. Build signals include use of the shared request builder prototypes and VDA flash structures. Runtime validation comes from successful image verification, successful flash-script status fields, flash revision strings such as `MM/DD/YYYY`, valid image type strings, `AF_NVR_VALID` being set after NVRAM validation, and absence of flash access timeout logs.
