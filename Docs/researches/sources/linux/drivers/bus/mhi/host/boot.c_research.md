# Research: sources/linux/drivers/bus/mhi/host/boot.c

## Purpose
Handles MHI host firmware and ramdump flows: preparing RDDM buffers, downloading RDDM images, loading boot firmware through BHI/BHIE/FBC paths, allocating firmware transfer buffers, and advancing the host state machine into READY.

## Important APIs/data structures
- Ramdump/RDDM:
  - `mhi_rddm_prepare()`
  - `mhi_download_rddm_image()`
  - internal panic path `__mhi_download_rddm_in_panic()`
- Firmware loading:
  - `mhi_fw_load_handler()`
  - `mhi_download_amss_image()`
  - `mhi_fw_load_bhi()`
  - `mhi_fw_load_bhie()`
  - `mhi_fw_load_type_get()`
- Buffer/table management:
  - `mhi_alloc_bhi_buffer()`
  - `mhi_alloc_bhie_table()`
  - `mhi_free_bhi_buffer()`
  - `mhi_free_bhie_table()`
  - `mhi_firmware_copy_bhie()`
- Uses `struct image_info`, `struct mhi_buf`, and `struct bhi_vec_entry` to describe contiguous or segmented firmware images.

## Control flow
- RDDM preparation populates the BHIE RX vector table and programs RXVEC registers so the device can DMA a crash dump into host memory.
- `mhi_download_rddm_image()` either:
  - uses the panic-safe polling path that forces SYS_ERR/RDDM without normal locking assumptions, or
  - waits on `state_event` until the RXVEC status reports transfer completion
- Firmware loading:
  - `mhi_fw_load_handler()` validates the PM state, captures the serial number from BHI, and decides whether firmware loading is needed based on execution environment.
  - Firmware bytes come either from `request_firmware()` or from controller-supplied `fw_data` in FBC mode.
  - It chooses BHI vs BHIE vs FBC using `mhi_fw_load_type_get()`.
  - `mhi_load_image_bhi()` uses one coherent buffer and writes BHI registers.
  - `mhi_load_image_bhie()` splits the image into segments plus a final vector table and writes BHIE registers.
  - On success it resets `dev_state` and, for FBC, may peel off a second ELF image and prebuild a BHIE vector table for later AMSS download.
  - It then transitions the device into READY with `mhi_ready_state_transition()`.
- `mhi_download_amss_image()` later uses the cached FBC vector table to push the mission firmware image and updates PM error state on failure.

## Dependencies
- Host-internal helpers from `internal.h`: PM-state helpers, register accessors, reset helpers, READY transition, execution-environment queries.
- DMA-coherent allocation APIs for firmware and vector tables.
- Firmware loader API `request_firmware()`.
- Wait queues and PM locking around MHI register access.

## Integration points
- Called by the larger host MHI state machine during device boot, firmware download, and crash-dump collection.
- Shares protocol constants and register offsets from `mhi/common.h`.
- Debug and PM state changes affect `state_event` waiters and host transition logic outside this file.

## Risks
- Firmware loading is highly stateful and depends on correct execution-environment detection, PM state, and device register access validity.
- Panic-path RDDM handling intentionally bypasses normal locking and assumes other CPUs are quiesced.
- FBC handling has extra complexity around split ELF images and deferred AMSS download.
- DMA buffer allocation failures or incorrect segment sizing prevent boot progress.

## Test/build signals
- `mhi_download_rddm_image()` is `EXPORT_SYMBOL_GPL()`, signaling external use by host-side error-handling code.
- Runtime logs include BHI/BHIE error register dumps, firmware load failures, and READY-state transition errors.
- Functional validation is successful boot firmware download, later AMSS load for FBC devices, and successful RDDM collection after device crashes.
