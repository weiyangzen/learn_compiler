# Research: sources/linux/drivers/platform/x86/amd/pmf/tee-if.c

## Purpose

`tee-if.c` implements the AMD PMF Smart PC policy engine interface to AMDTEE. It loads a policy binary from firmware memory, initializes the trusted application, periodically invokes policy enactment, translates returned policy actions into PMF firmware commands or Linux input events, and tears down TEE resources during driver cleanup.

## Important APIs/Data Structures

- `amd_pmf_init_smart_pc()` is the Smart PC setup entry point.
- `amd_pmf_tee_init()` opens an AMDTEE context, opens a TA session, allocates shared memory, and maps the shared buffer.
- `amd_pmf_start_policy_engine()` validates the policy binary cookie and starts TA initialization plus delayed enactment work.
- `amd_pmf_invoke_cmd_enact()` fills TA inputs, invokes the policy enact command, and applies returned actions.
- `amd_pmf_apply_policies()` maps `PMF_POLICY_*` action IDs to PMF commands, BIOS outputs, and input key events.
- `dev->policy_buf`, `dev->policy_sz`, `dev->shbuf`, `dev->fw_shm_pool`, `dev->prev_data`, and `dev->pb_work` carry policy state, shared memory, deduplication state, and periodic work scheduling.

## Control Flow

Initialization first checks BIOS Smart PC support, prepares delayed work, asks firmware to expose DRAM policy storage, maps the resource, copies the policy binary, and rejects all-`0xff` buffers. It allocates previous-action tracking state, then tries each UUID in `amd_pmf_ta_uuid`: open TEE, start the policy engine, and keep the first successful session. Debug builds can sideload a policy binary through debugfs when `pb_side_load` is enabled.

`amd_pmf_start_policy_engine()` validates the cookie at `POLICY_COOKIE_OFFSET`, trims `policy_sz` to the cookie length plus header padding, and calls `amd_pmf_invoke_cmd_init()`. On success it marks Smart PC enabled and schedules the first enactment after `pb_actions_ms * 3`. Each delayed work iteration calls `amd_pmf_invoke_cmd_enact()` and reschedules itself at `pb_actions_ms`.

The enact path clears shared memory, writes the command ID and interface version, populates TA inputs, invokes AMDTEE, and applies returned actions only when the TA reports success and a nonzero action count. Power actions are deduplicated against `dev->prev_data`; system-state actions emit input key press/release events; BIOS-output actions call `amd_pmf_smartpc_apply_bios_output()`.

## Dependencies

This file depends on Linux TEE APIs, debugfs in debug builds, input subsystem key reporting, UUID handling, and PMF structures/macros from `pmf.h`. It calls PMF firmware helpers such as `amd_pmf_send_cmd()`, `amd_pmf_populate_ta_inputs()`, `amd_pmf_dump_ta_inputs()`, `amd_pmf_set_dram_addr()`, `apmf_check_smart_pc()`, and `amd_pmf_smartpc_apply_bios_output()`.

## Integration Points

The file integrates three domains: BIOS-provided policy binary storage, AMDTEE TA invocation, and PMF firmware command application. It also exposes TA-requested suspend/sleep/screen-lock transitions through an input device named `PMF-TA output events`. Debug integration is through `debugfs` path `pb/update_policy`, guarded by `CONFIG_AMD_PMF_DEBUG` and `pb_side_load`.

## Risks

Policy length validation is critical because the policy buffer is copied into TA shared memory; malformed cookie lengths or unexpected TA structure sizes could cause incorrect initialization. The debug sideload path reallocates device-managed buffers and starts the policy engine from user input, so it must remain debug-only. `amd_pmf_update_bios_output()` accepts the BIOS output index mapping result into a `u32`; if an invalid action reached it, `-EINVAL` would become a large unsigned index, though callers currently route only recognized BIOS output action IDs. Enact work reschedules continuously, so cleanup must cancel delayed work before freeing TEE resources, which `amd_pmf_deinit_smart_pc()` does.

## Test/Build Signals

Build coverage requires `CONFIG_TEE`, AMD PMF support, and Smart PC TA structures from `pmf.h`. Runtime success signals include a valid policy binary, a TEE context/session, allocated shared memory, `smart_pc_enabled = true`, and periodic policy actions updating PMF command values only when changed. Debug builds can validate policy parsing via hex dumps and policy sideload through debugfs. Cleanup should leave no scheduled `pb_work` and should close the TEE session and context.
