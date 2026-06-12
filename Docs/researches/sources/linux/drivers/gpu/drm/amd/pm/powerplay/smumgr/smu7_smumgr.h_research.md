# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.h

## Purpose

This header defines the shared SMU7 backend structure and declares common SMU7 helper APIs. It is the contract between ASIC-specific SMU7-family implementations, such as Polaris, and the shared SRAM, mailbox, firmware-loading, and cleanup routines in `smu7_smumgr.c`.

## Important APIs/Data Structures

- `SMC_RAM_END`: generic SMU7 SMC RAM limit used for bounds checks.
- `struct smu7_buffer_entry`: describes a BO-backed buffer with byte size, GPU memory address, CPU mapping, and BO handle.
- `struct smu7_smumgr`: shared backend fields for SMU/header buffers, firmware TOC pointer, firmware-discovered table offsets, security key selection, ACPI optimization, and AVFS BTC parameter.
- Public helper prototypes include:
  - `smu7_copy_bytes_to_smc()`
  - `smu7_program_jump_on_start()`
  - `smu7_is_smc_ram_running()`
  - `smu7_send_msg_to_smc()` and `smu7_send_msg_to_smc_with_parameter()`
  - `smu7_get_argument()`
  - `smu7_convert_fw_type_to_cgs()`
  - `smu7_read_smc_sram_dword()` and `smu7_write_smc_sram_dword()`
  - `smu7_request_smu_load_fw()`, `smu7_check_fw_load_finish()`, `smu7_reload_firmware()`, `smu7_upload_smu_firmware_image()`
  - `smu7_init()`, `smu7_smu_fini()`, and `smu7_setup_pwr_virus()`

## Control Flow

The header itself has no executable control flow. In normal use, an ASIC-specific SMU manager allocates a backend whose first member is `struct smu7_smumgr`, assigns it to `hwmgr->smu_backend`, and then calls `smu7_init()` to allocate common buffers. The ASIC-specific start path uploads the SMU firmware image and later calls `smu7_request_smu_load_fw()` to load secondary firmware images. Cleanup uses `smu7_smu_fini()`.

Other callbacks call the declared SRAM and mailbox helpers throughout DPM table setup and runtime updates.

## Dependencies

The header includes `pp_endian.h` and relies on definitions for `struct pp_hwmgr`, `struct amdgpu_bo`, `struct SMU_DRAMData_TOC`, and `enum cgs_ucode_id` being available through surrounding AMDGPU/PowerPlay includes. The actual function implementations depend on SMU7 message ids, firmware ids, and CGS register/firmware APIs.

## Integration Points

The most important integration point is structural: `struct smu7_smumgr` is intentionally embeddable inside larger ASIC-private backends. Shared helpers cast `hwmgr->smu_backend` to `struct smu7_smumgr *`, so derived backends must keep this object at offset zero.

The function declarations are used by ASIC-specific files to wire common SMU7 behavior into their `pp_smumgr_func` callback tables. The offset fields in `struct smu7_smumgr` are populated by ASIC firmware-header processing and then consumed by both common firmware-loading code and ASIC-specific DPM writes.

## Risks

- The offset-zero embedding convention is implicit and easy to break.
- The header exposes low-level SRAM and mailbox primitives; callers must provide valid firmware offsets and SMC limits.
- BO fields must be managed consistently between `smu7_init()` and `smu7_smu_fini()`; partial initialization requires careful unwind in ASIC-specific code.
- Firmware TOC and table-offset fields are shared mutable state between common and ASIC-specific code.

## Test/Build Signals

Compile-time coverage comes from building all SMU7-family managers that include this header. Runtime validation includes successful common buffer allocation, firmware upload/load completion, correct firmware table offsets, and no use-after-free or invalid cast in SMU7-derived backend cleanup.
