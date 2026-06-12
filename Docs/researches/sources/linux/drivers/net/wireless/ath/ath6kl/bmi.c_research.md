# Research: sources/linux/drivers/net/wireless/ath/ath6kl/bmi.c

## Purpose
This file implements the ath6kl Bootloader Messaging Interface host commands used during target boot. BMI lets the host query target identity, read/write target memory and registers, execute bootloader code, set the app start address, and download firmware data before `BMI_DONE` closes the bootloader window.

## Important APIs/Data Structures
- `ath6kl_bmi_init()` sizes and allocates `ar->bmi.cmd_buf` from `ar->bmi.max_data_size`.
- `ath6kl_bmi_cleanup()` frees the BMI command buffer.
- `ath6kl_bmi_reset()` clears the `done_sent` guard for a fresh boot attempt.
- `ath6kl_bmi_done()` sends `BMI_DONE` once and blocks future BMI commands.
- `ath6kl_bmi_get_target_info()` sends `BMI_GET_TARGET_INFO`, handles USB versus non-USB response shape, and validates sentinel/byte-count format.
- `ath6kl_bmi_read()` and `ath6kl_bmi_write()` chunk target memory transfers by maximum BMI data size.
- `ath6kl_bmi_execute()`, `ath6kl_bmi_set_app_start()`, `ath6kl_bmi_reg_read()`, and `ath6kl_bmi_reg_write()` implement scalar bootloader commands.
- `ath6kl_bmi_lz_stream_start()`, `ath6kl_bmi_lz_data()`, and `ath6kl_bmi_fast_download()` implement compressed firmware download flow.

## Control Flow
Every command first rejects calls after `done_sent`, then builds a little command packet in `ar->bmi.cmd_buf` and passes it to `ath6kl_hif_bmi_write()`. Commands with responses call `ath6kl_hif_bmi_read()` and copy results into caller buffers. Memory read/write and LZ data paths loop until all data is transferred, splitting chunks to fit the BMI command buffer. `ath6kl_bmi_fast_download()` starts an LZ stream at the target address, sends all aligned data, pads any trailing unaligned bytes to a 32-bit word, then starts a fake stream at address zero to flush target caches.

## Dependencies
The file depends on `core.h` for `struct ath6kl` and BMI state, `hif-ops.h` for BMI transport operations, `target.h` for target constants, and debug/error logging. It relies on `ar->hif_type`, `ar->bmi.max_data_size`, `ar->bmi.max_cmd_size`, and the HIF implementation's command-credit/transport behavior.

## Integration Points
- Called early by `ath6kl_core_init()` before WMI/HTC runtime startup.
- Used by firmware/OTP/patch download code to populate target memory and boot the application.
- The target info result drives hardware parameter selection and wiphy hardware version reporting.
- HIF bus implementations provide the actual BMI read/write transport for SDIO or USB.
- `ath6kl_bmi_write_hi32()` and read helpers from the header build on these commands for host-interest values.

## Risks
- BMI is valid only before `BMI_DONE`; bypassing the guard would race or confuse runtime firmware.
- Chunk sizing is subtle: command header sizes, max command size, and max data size must agree with HIF and target firmware.
- `ath6kl_bmi_write()` adjusts `len_remain` upward for unaligned final writes after copying padded data, which is intentional but easy to break.
- Target-info compatibility handling rejects mismatched byte counts; new firmware structures require coordinated host changes.
- The shared command buffer means concurrent BMI callers would corrupt packets; BMI is expected to run in serialized boot context.

## Test/Build Signals
- Build coverage requires HIF BMI ops and BMI constants/prototypes.
- Runtime boot logs should show successful target info retrieval and no "bmi done sent already" command errors.
- Firmware download tests should cover aligned and unaligned image lengths, USB and non-USB target-info paths, register read/write helpers, and error unwinding after HIF transfer failures.
