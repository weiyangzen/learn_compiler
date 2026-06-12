# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/common_baco.c

## Purpose

`common_baco.c` provides the table-driven command interpreter used by multiple chip-specific BACO implementations. It abstracts register writes, read-modify-writes, polling waits, and delays over simple command-entry arrays.

## Important APIs/data structures

- `baco_program_registers()` interprets `struct baco_cmd_entry` tables with direct register offsets.
- `soc15_baco_program_registers()` interprets `struct soc15_baco_cmd_entry` tables by combining SOC15 IP/instance/segment offsets from `adev->reg_offset` with per-entry register offsets.
- Internal `baco_cmd_handler()` executes `CMD_WRITE`, `CMD_READMODIFYWRITE`, `CMD_WAITFOR`, `CMD_DELAY_MS`, and `CMD_DELAY_US`.
- Internal `baco_wait_register()` polls a register once per millisecond for up to 5000 iterations.

## Control flow

For each table entry, the program functions update the current register when the command references a register-bearing operation, then pass command fields to `baco_cmd_handler()`. Delay entries reuse the most recent register value but only consume the timeout. Wait entries call `baco_wait_register()`, which sleeps 1 ms, reads the register, and stops when `(data & mask)` equals the expected value or timeout expires. Any failed command aborts the table and returns `false`.

## Dependencies

The file depends on `common_baco.h`, `struct pp_hwmgr`, `struct amdgpu_device`, Linux `msleep()`/`udelay()`, and AMDGPU MMIO macros `RREG32`/`WREG32`. SOC15 mode depends on `adev->reg_offset[hwip][inst][seg]` being populated.

## Integration points

CI, Fiji, Polaris, and other BACO files define static command tables and call this interpreter to execute hardware sequences. The interpreter centralizes common error handling and register access for both legacy direct-MMIO and SOC15 offset-based BACO flows.

## Risks

`CMD_WRITE` writes `value << shift` directly rather than preserving unrelated bits; command tables must use `CMD_READMODIFYWRITE` when bit preservation is required. `baco_wait_register()` ignores the per-entry timeout field and always uses a 5000 ms loop, so table timeout values document expectations but do not bound the wait. Delay entries rely on `timeout`, while wait entries rely on `mask`/`val` matching the raw masked register value.

## Test/build signals

Build signals include successful compilation with all BACO tables. Runtime signals are successful BACO state transitions without invalid-command warnings or wait failures. Hardware validation should cover both direct and SOC15 command paths because register address calculation differs.
