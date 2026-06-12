# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_baco.c

## Purpose

`vega10_baco.c` implements the Vega10 BACO state transition routine. BACO is controlled through ordered SOC15 register programming plus SMC messaging. The file defines the register command sequences needed before entry, during entry, during exit, and after exit cleanup, then exposes `vega10_baco_set_state()`.

The implementation is intentionally compact: it delegates individual register operations to `soc15_baco_program_registers()` and state discovery to `smu9_baco_get_state()`.

## Important APIs/Data Structures

- `vega10_baco_set_state(struct pp_hwmgr *hwmgr, enum BACO_STATE state)` is the only exported function. It compares the current BACO state against the requested state and runs the relevant transition sequence.
- `struct soc15_baco_cmd_entry` arrays encode hardware operations:
  - `pre_baco_tbl` disables or masks preparatory NBIF behavior, including doorbell monitoring, frame-buffer enable, D-state bypass, and reset interrupt masking.
  - `enter_baco_tbl` waits for SOC idle, enables BACO controls, asserts isolation/reset/refclk-off/power-off bits, delays, and waits for BACO mode.
  - `exit_baco_tbl` reverses the entry sequence, clears power-off/isolation/reset/BACO enable bits, and waits for exit completion.
  - `clean_baco_tbl` clears BIOS scratch registers after exit.
- `enum BACO_STATE` drives the IN versus OUT branch.

## Control Flow

1. `vega10_baco_set_state()` calls `smu9_baco_get_state()` to read the current hardware state.
2. If the current state already equals the requested state, it returns success without programming registers.
3. For `BACO_STATE_IN`:
   - Program `pre_baco_tbl`.
   - Send `PPSMC_MSG_EnterBaco` through `smum_send_msg_to_smc()`.
   - Program `enter_baco_tbl`.
   - Return success only when the expected helper calls report success according to this file's convention.
4. For `BACO_STATE_OUT`:
   - Sleep for 20 ms to satisfy the hardware requirement between regulator off and on.
   - Program `exit_baco_tbl`.
   - Program `clean_baco_tbl`.
   - Return success if both sequences complete.
5. Any unsupported state or failed transition path returns `-EINVAL`.

## Dependencies

- AMDGPU/SOC15 headers: `amdgpu.h`, `soc15.h`, `soc15_hw_ip.h`, `vega10_ip_offset.h`, and `soc15_common.h`.
- Register definitions: `vega10_inc.h`.
- SMU messaging: `vega10_ppsmc.h`.
- BACO declarations and shared SMU9 BACO helpers: `vega10_baco.h`, which includes `smu9_baco.h`.
- Kernel delay support through `msleep()` is used for the exit path.

## Integration Points

- `vega10_hwmgr.c` installs `vega10_baco_set_state` as the Vega10 hardware-manager `.set_asic_baco_state` callback.
- `smu9_baco_get_state()` is paired with this setter through the same function table, providing get/set BACO operations to higher layers.
- Register sequences use SOC15 command abstractions rather than open-coded register writes, so the actual read-modify-write, wait, delay, and write semantics are provided by common BACO infrastructure.
- `PPSMC_MSG_EnterBaco` coordinates the register path with SMU firmware.

## Risks

- The register ordering is hardware-sensitive. Reordering entry or exit operations could leave the ASIC partially isolated, powered, or unable to report BACO mode correctly.
- The return convention of `soc15_baco_program_registers()` is critical. This code treats a truthy return from that helper as success in multiple places; a helper contract change would invert behavior.
- `smu9_baco_get_state()` return value is ignored, so a failed state read may leave `cur_state` unreliable before the equality check.
- The exit path has a fixed 20 ms delay for regulator timing. Too short a delay risks hardware instability; too long a delay affects resume latency.
- Unsupported target state values fail late with `-EINVAL`.

## Test/Build Signals

- Build signal: all register names and masks from `vega10_inc.h` and SOC15 headers must resolve.
- Link signal: `smu9_baco_get_state()`, `soc15_baco_program_registers()`, and `smum_send_msg_to_smc()` must be available.
- Runtime BACO entry signal: the SMC accepts `PPSMC_MSG_EnterBaco`, `enter_baco_tbl` waits observe BACO mode, and callers see `BACO_STATE_IN`.
- Runtime BACO exit signal: `exit_baco_tbl` waits clear BACO exit/mode bits, scratch registers are cleared, and callers see `BACO_STATE_OUT`.
