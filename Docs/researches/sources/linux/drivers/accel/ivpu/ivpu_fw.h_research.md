# Research: sources/linux/drivers/accel/ivpu/ivpu_fw.h

## Purpose
Declares the firmware-management state and public entry points for requesting, parsing, loading, and boot-parameter setup of IVPU firmware.

## Important APIs/Data Structures
- `struct ivpu_fw_info` stores firmware file metadata, buffer objects for boot params/version/runtime/logs, load addresses, entry points, trace settings, DVFS mode, preemption buffer sizes, boot mode state, and heartbeat tracking.
- Public APIs: `ivpu_is_within_range`, `ivpu_fw_init`, `ivpu_fw_fini`, `ivpu_fw_load`, and `ivpu_fw_boot_params_setup`.
- Inline helpers: `ivpu_fw_is_warm_boot()` and `ivpu_fw_preempt_buf_size()`.
- Constants `FW_VERSION_HEADER_SIZE` and `FW_VERSION_STR_SIZE` size firmware version storage.

## Control Flow
This header exposes the firmware lifecycle used by the rest of the driver:
1. `ivpu_fw_init` acquires and validates the firmware image and allocates backing buffers.
2. `ivpu_fw_load` copies the runtime image into the mapped runtime BO.
3. `ivpu_fw_boot_params_setup` populates boot parameters before each boot.
4. `ivpu_fw_fini` tears down memory and releases the firmware blob.

## Dependencies
- Includes `vpu_boot_api.h` and `vpu_jsm_api.h`.
- Forward-declares `struct ivpu_bo`, `struct ivpu_device`, and `struct vpu_boot_params`.

## Integration Points
- Used by probe/init, boot, reset, debugfs, coredump, and IPC code.
- The firmware BO fields link directly into GEM and MMU subsystems.
- The trace and DVFS fields are shared with debugfs runtime knobs.

## Risks
- The struct mixes persistent configuration and per-boot state, so stale fields after reset would be dangerous.
- Address and size fields are firmware-trust boundaries; invalid values can propagate into MMU mapping and memory writes.

## Test/Build Signals
- Build signal is successful compilation of all firmware-call sites.
- Runtime signals are successful firmware request/parse/load, correct warm-vs-cold boot behavior, and valid boot parameter programming.
