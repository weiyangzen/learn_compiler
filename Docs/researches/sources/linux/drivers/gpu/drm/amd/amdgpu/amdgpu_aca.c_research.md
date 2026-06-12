# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_aca.c

## Purpose
`amdgpu_aca.c` implements Accelerator Check Architecture error collection and dispatch for AMDGPU RAS. It retrieves valid ACA banks from SMU callbacks, filters banks by hardware IP, dispatches them to registered handles, caches error counts, exposes sysfs/debugfs views, and optionally generates CPER records.

## Important APIs/Data Structures
- Public lifecycle and management APIs include `amdgpu_aca_init()`, `amdgpu_aca_fini()`, `amdgpu_aca_reset()`, `amdgpu_aca_set_smu_funcs()`, `amdgpu_aca_add_handle()`, and `amdgpu_aca_remove_handle()`.
- Query APIs include `amdgpu_aca_get_error_data()`, `aca_bank_info_decode()`, `aca_bank_check_error_codes()`, `amdgpu_aca_smu_set_debug_mode()`, and `amdgpu_aca_smu_debugfs_init()`.
- Internal containers include `struct aca_banks`, `struct aca_bank_node`, `struct aca_error`, `struct aca_error_cache`, and `struct aca_bank_error`.
- `aca_hwid_mcatypes` maps ACA HW IP types to MCA hardware IDs and MCA types for SMU, PCS XGMI, and UMC.
- Registered `struct aca_handle` objects provide `aca_bank_ops` parser and validity hooks.

## Control Flow
ACA updates start in `amdgpu_aca_get_error_data()` or debugfs dump paths. The requested error type is mapped to an SMU bank type, `aca_banks_update()` checks whether an update should run, asks SMU for the valid bank count, reads each bank, logs raw registers, filters special poisoned UE cases, and appends valid banks to a temporary list. Banks are dispatched to every matching handle. Handle parsers typically call back into `aca_error_cache_log_bank_error()` to accumulate per-socket/per-die counts. The query path then drains cached deferred errors and the requested error class into `ras_err_data`.

## Dependencies
This file depends on `amdgpu.h`, `amdgpu_aca.h`, and `amdgpu_ras.h`. It calls SMU-provided `struct aca_smu_funcs`, RAS statistics helpers, RAS event logging, `amdgpu_ras_aca_sysfs_read()`, `amdgpu_ras_set_aca_debug_mode()`, CPER generators, debugfs helpers, sysfs group APIs, list handling, mutexes, atomics, and kernel allocation helpers.

## Integration Points
ACA integrates with RAS blocks that register `aca_handle` instances. SMU firmware supplies bank enumeration and decoding hooks. Sysfs files are added under the device `ras` group as `aca_<name>`. Debugfs exposes `aca_debug_mode`, `aca_ue_dump`, and `aca_ce_dump`. CPER generation connects ACA bank records to platform error reporting when `adev->cper.enabled` is set.

## Risks
- `aca_handle_is_valid()` naming is counterintuitive: it returns true for an unregistered-looking handle, and the public query treats that as unsupported.
- UE bank updates are suppressed after the first interrupt-triggered update via `ue_update_flag`; incorrect reset of the flag could undercount or double-count.
- Deferred errors are routed through the UMC handle even if sourced from another bank type, so handle registration and parser assumptions must align.
- CPER generation separates UE and deferred banks; mistakes can produce misleading platform error records.
- Sysfs reads clear cached data through the RAS query path, making read side effects important.

## Test/Build Signals
Build signals include `amdgpu_aca.o` in the core AMDGPU object list and successful debugfs/sysfs compilation with optional debugfs. Runtime signals include correct RAS sysfs counts for CE, UE, and deferred errors, raw bank dumps in debugfs, successful SMU debug-mode toggling, no duplicate UE counts across recovery, and CPER record generation when enabled.
