# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu_internal.h

## Purpose

This header defines the internal dispatch macros that call optional chip-specific SMU PPT callbacks through `smu->ppt_funcs`. It lets common swSMU code invoke a large set of ASIC-specific operations with default return values when a callback is absent.

## Important APIs/Data Structures

- `smu_ppt_funcs(intf, ret, smu, args...)` is the base macro that checks `smu->ppt_funcs->intf` and either calls it or returns the supplied default.
- Wrapper macros cover lifecycle, firmware, table, power, display, feature, thermal, DPM, I2C, fan, policy, config table, RLC, WBRF, UCLK shadow, and RAS-driver hooks.
- Notable wrappers include `smu_init_microcode()`, `smu_init_smc_tables()`, `smu_check_fw_version()`, `smu_write_pptable()`, `smu_system_features_control()`, `smu_feature_get_enabled_mask()`, `smu_smc_read_sensor()`, `smu_asic_set_performance_level()`, `smu_get_asic_power_limits()`, and `smu_get_ras_smu_drv()`.

## Control Flow

- Common code invokes a `smu_*` macro, the macro resolves the relevant function pointer in `smu->ppt_funcs`, and the chip-specific implementation runs if present.
- If the function pointer is missing, the macro returns the encoded default such as `0`, `false`, `-EINVAL`, or `-EOPNOTSUPP`.
- This dispatch pattern keeps optional functionality local to each PPT implementation while preserving a uniform call surface for common code.

## Dependencies

- Depends on `struct smu_context` containing a valid `ppt_funcs` pointer with fields matching each macro name.
- Depends on Linux errno values and boolean conventions for default return behavior.
- The macro names must remain synchronized with the `struct pptable_funcs` definition elsewhere in swSMU.

## Integration Points

- Used internally by `amdgpu_smu.c` and other common swSMU code to invoke chip-specific callbacks.
- Chip-specific PPT files populate `smu->ppt_funcs` through functions such as `smu_v15_0_8_set_ppt_funcs()`.
- Provides a key abstraction boundary between common PM logic and ASIC-family-specific firmware behavior.

## Risks

- Because the wrappers are macros, type checking and side-effect visibility are weaker than with inline functions.
- Default return values encode policy; choosing `0` for a missing callback can make unsupported behavior look successful.
- Any rename or signature change in `ppt_funcs` must be reflected here or build failures and subtle dispatch bugs follow.

## Test/Build Signals

- Build signal: swSMU common code compiles with all macro expansions and chip PPT structs provide matching callback names.
- Runtime signal: optional operations gracefully no-op where unsupported and return meaningful errors where callers need failure visibility.
- Regression signal: unexpected success from missing callbacks or `-EOPNOTSUPP` on previously supported hardware indicates dispatch/default mismatch.
