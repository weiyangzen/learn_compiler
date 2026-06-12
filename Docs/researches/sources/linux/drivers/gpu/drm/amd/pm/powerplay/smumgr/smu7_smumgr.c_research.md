# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.c

## Purpose

This file provides shared SMU7 support for AMD PowerPlay ASICs that use the VI-era SMC interface. It implements SRAM read/write helpers, SMC mailbox messaging, firmware table-of-contents construction for microcode loading, SMU firmware upload, optional power-virus setup for AVFS/BTC flows, backend buffer allocation, and cleanup.

Polaris-specific code and other SMU7-family managers call these helpers rather than reimplementing basic SMC transport and firmware-loading mechanics.

## Important APIs/Data Structures

- `smu7_copy_bytes_to_smc()`: writes an arbitrary byte buffer to SMC SRAM, handling 4-byte alignment and preserving partial trailing words.
- `smu7_read_smc_sram_dword()` / `smu7_write_smc_sram_dword()`: dword SRAM accessors.
- `smu7_send_msg_to_smc()` / `smu7_send_msg_to_smc_with_parameter()`: mailbox message transport using `SMC_RESP_0`, `SMC_MESSAGE_0`, and `SMC_MSG_ARG_0`.
- `smu7_convert_fw_type_to_cgs()`: maps SMU firmware TOC ids to CGS firmware ids.
- `smu7_request_smu_load_fw()`: constructs or reuses an `SMU_DRAMData_TOC`, points the SMU at the driver/header buffers, requests `PPSMC_MSG_LoadUcodes`, and validates load completion.
- `smu7_upload_smu_firmware_image()`: selects the SMU or secure-kicker firmware image and writes it into SMC SRAM.
- `smu7_init()` / `smu7_smu_fini()`: allocate/free the header buffer, SMU buffer, TOC, and backend private state.
- `smu7_setup_pwr_virus()`: programs prebuilt power-virus register/DFY command tables for AVFS/BTC validation flows.

The shared backend data is `struct smu7_smumgr`, declared in `smu7_smumgr.h`.

## Control Flow

SRAM writes begin with `smu7_set_smc_sram_address()`, which validates alignment and range, writes `mmSMC_IND_INDEX_11`, and disables auto-increment. `smu7_copy_bytes_to_smc()` then writes full 32-bit words in big-endian byte order. If a partial tail remains, it reads the original SRAM dword, merges the new high-order bytes, and writes the combined value back.

Mailbox messaging waits for the previous response to become nonzero, logs unsupported or failed previous messages, clears the response register, writes the new message, waits again, and logs unsupported or failed responses. The parameter variant writes `mmSMC_MSG_ARG_0` before dispatching the message.

Firmware loading starts with `smu7_request_smu_load_fw()`. It initializes AMDGPU ucode BOs, clears `UcodeLoadStatus` if the soft-register offset is known, selects a firmware mask based on chip generation and VF mode, creates the TOC if needed, populates TOC entries with firmware versions/addresses/sizes from CGS, copies the TOC into the header BO, sends header/SMU buffer addresses to firmware, requests `PPSMC_MSG_LoadUcodes`, and waits for the expected status bits through `smu7_check_fw_load_finish()`.

SMU firmware-image upload is separate from secondary microcode loading. `smu7_upload_smu_firmware_image()` chooses `UCODE_ID_SMU` or `UCODE_ID_SMU_SK` based on `security_hard_key`, records kicker and version information, then streams the image into SMC SRAM at `0x20000` via `smu7_upload_smc_firmware_data()`.

Initialization through `smu7_init()` assumes `hwmgr->smu_backend` already points to a compatible backend, typically an ASIC-specific struct with `struct smu7_smumgr` at its start. It allocates the header buffer for the TOC, skips the large SMU buffer for VF mode, and marks AVFS support when hardware support and the feature mask agree. `smu7_smu_fini()` releases those allocations, frees the TOC, frees the backend, and clears the pointer.

## Dependencies

This file depends on CGS register and firmware APIs, SMU7 firmware id/message definitions from `smu_ucode_xfer_vi.h` and `smu7_ppsmc.h`, register macros from the surrounding AMDGPU headers, PowerPlay assertion/logging helpers, AMDGPU BO allocation, and the Polaris power-virus table header.

It also calls generic wrappers such as `smum_send_msg_to_smc_with_parameter()` and `smum_get_offsetof()`, which route back through the active ASIC callback table for offsets and locked message transport.

## Integration Points

ASIC-specific SMU managers use this file as a shared implementation library. Polaris wires SMU7 messaging, firmware loading, firmware-load completion, argument readback, and cleanup directly into `polaris10_smu_funcs`. The TOC path integrates CGS firmware discovery with SMU firmware loading, while SRAM helpers are reused by table-population code that writes ASIC-specific DPM structures to firmware memory.

## Risks

- The backend-cast convention relies on ASIC-specific backends embedding `struct smu7_smumgr` at offset zero.
- Several public message helpers log SMU failures but return 0, so higher layers may miss firmware rejection unless they inspect logs or response registers.
- SRAM writes require strict alignment and limit checks; wrong limits or offsets can corrupt SMC firmware memory.
- VF mode alters firmware masks and image-size handling by subtracting a digest; incorrect VF detection can load malformed firmware data.
- TOC allocation is cached and reused. If firmware or BO state changes unexpectedly, stale TOC entries could be used.
- Power-virus programming directly writes graphics/CP registers and is inherently hardware-risky.

## Test/Build Signals

Build validation requires this file to compile with SMU7 firmware definitions, CGS APIs, and power-virus table declarations. Runtime signals include successful SMU firmware upload, successful `PPSMC_MSG_LoadUcodes`, matching `UcodeLoadStatus` bits, working mailbox responses, valid SRAM reads/writes, correct BO cleanup, and AVFS support toggling only when firmware/hardware support it.
