# Research: sources/linux/drivers/gpu/drm/amd/ras/ras_mgr/amdgpu_ras_mgr.c

## Purpose

This file is the AMDGPU RAS manager lifecycle and integration layer. It creates and configures a `ras_core_context`, registers the RAS IP block, bridges AMDGPU interrupts and commands into rascore, manages readiness/enabled state, and exposes helper functions used by the rest of AMDGPU RAS code.

## Important APIs/Data Structures

- `ras_v1_0_ip_block` registers the manager as an AMDGPU IP block with `sw_init`, `sw_fini`, `hw_init`, and `hw_fini`.
- `amdgpu_ras_mgr_get_context()` retrieves `struct amdgpu_ras_mgr` from `adev->psp.ras_context.ras`.
- Public helpers include `amdgpu_enable_uniras()`, `amdgpu_uniras_enabled()`, interrupt handlers, `amdgpu_ras_mgr_update_ras_ecc()`, `amdgpu_ras_mgr_reset_gpu()`, `amdgpu_ras_mgr_handle_ras_cmd()`, reset hooks, and bad-page lookup.
- Configuration helpers populate `struct ras_core_config` with ACA, EEPROM, MP1, NBIO, PSP, UMC, system-function, poison, and firmware-feature settings.
- Event manager state is initialized per XGMI hive or per device through `ras_event_manager`.

## Control Flow

- `sw_init` enables unified RAS only for selected hardware/debug paths, allocates `amdgpu_ras_mgr`, creates rascore configuration, initializes process handling, runs `ras_core_sw_init()`, and initializes VF support when needed.
- `hw_init` routes VF devices to virtual RAS hardware init and physical devices to `ras_core_hw_init()`, then marks the manager ready and enables rascore status.
- Interrupt handlers check readiness, classify UMC poison creation versus non-UMC consumption/fatal events, generate sequence numbers, and dispatch to `amdgpu_ras_process_*` or rascore handlers.
- Command handling allocates a page-sized `ras_cmd_ctx`, copies caller input, calls `amdgpu_ras_submit_cmd()`, copies output only when both transport and command response succeeded, and frees the context.
- Pre/post-reset hooks pause/resume event processing or delegate to VF virtual RAS reset hooks.

## Dependencies

- Depends on AMDGPU core state, PSP RAS context, reset domains, XGMI hive state, DPM/SMU RAS helpers, GMC memory geometry, SR-IOV status, and module parameters such as `amdgpu_bad_page_threshold`.
- Depends on rascore APIs including `ras_core_create()`, lifecycle calls, status checks, ECC update, IRQ handling, GPU reset state, EEPROM helpers, UMC helpers, command helpers, and NPS page conversion.
- Installs manager-specific system, EEPROM, MP1, NBIO, and PSP function tables.

## Integration Points

- The AMDGPU IP block framework invokes lifecycle hooks through `ras_v1_0_ip_block`.
- Other AMDGPU RAS code calls the public manager helpers for interrupts, reset, RMA state, command execution, and bad-page checks.
- Rascore calls back into AMDGPU through the `amdgpu_ras_sys_fn` table configured here.
- SR-IOV VFs integrate through `amdgpu_virt_ras_*` rather than direct physical rascore hardware init.

## Risks

- Readiness gating is critical; many public helpers return `-EPERM` or false if the manager or rascore is not ready.
- `sw_init` error cleanup frees the manager but must stay synchronized with partially initialized process/rascore/VF state.
- Command input is copied into a fixed page-sized context without local validation of `input_size` against `RAS_CMD_MAX_IN_SIZE`.
- Event sequence numbers may be hive-shared; incorrect hive initialization can break cross-node event ordering.

## Test/Build Signals

- Build signal: `ras_v1_0_ip_block` links with AMDGPU IP discovery and all configured rascore/system backends.
- Runtime signal: logs report "AMDGPU RAS Is Ready.", unified RAS status is enabled, interrupts produce sequence-numbered logs, and RAS commands return expected responses.
- Failure signal: `Invalid ras suspend/resume`, `Failed to create ras core`, or repeated `-EPERM` from helpers indicates lifecycle/readiness ordering problems.
