# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dce/dce_dmcu.c

## Purpose
Implements DCE/DCN Display Microcontroller Unit operations. It loads IRAM, initializes firmware, exchanges mailbox commands for PSR/backlight/PHY/EDID/secure display features, reports PSR state, and exposes generation-specific `dmcu_funcs` tables.

## Important APIs/data structures
- Constructors: `dce_dmcu_create()`, `dcn10_dmcu_create()`, `dcn20_dmcu_create()`, `dcn21_dmcu_create()`, and `dce_dmcu_destroy()`.
- Function tables: `dce_funcs`, `dcn10_funcs`, `dcn20_funcs`, and `dcn21_funcs`.
- PSR setup uses `struct psr_context` packed into `union dce_dmcu_psr_config_data_reg1/2/3`.
- Mailbox commands include PSR enable/exit/setup, wait-loop update, DMCU init, IRAM init, PHY lock/unlock, fractional PWM, CRC window notifications, and EDID CEA exchange.

## Control flow
Legacy DCE loading enables host IRAM access, writes bytes, and disables access. DCN10 first reads `DC_DMCU_SCRATCH` to determine unloaded, loaded-uninitialized, or running state; uninitialized firmware receives boundary, ABM step size, and USB-C transmitter interrupt mask before `MCP_INIT_DMCU`. PSR setup programs link encoder fast training and secondary packet state, enables the selected static-screen interrupt, writes three mailbox data registers, and signals the DMCU. PSR enable/exit waits for mailbox readiness and optionally polls IRAM PSR state. DCN20 adds PHY lock/unlock; DCN21 gates init on PSP/DMCUB scratch state when auto-load is expected.

## Dependencies
Depends on `dce_dmcu.h`, generic `dmcu.h`, link encoder functions, DC context/config/link state, register helpers, firmware scratch registers, and optional `CONFIG_DRM_AMD_SECURE_DISPLAY` secure-display callbacks.

## Integration points
Resource pools create DMCU objects for ASIC generations and expose them through the generic DMCU interface. PSR code, backlight/ABM logic, link encoder programming, secure display, and EDID CEA/AMD VSDB handling call through `dmcu_funcs`.

## Risks
Mailbox operations are timing-sensitive and depend on `MASTER_COMM_INTERRUPT` clearing. Several routines silently no-op when firmware is not running. `dcn10_send_edid_cea()` accepts `length <= 8` but unconditionally packs eight bytes, so callers must provide a buffer with at least eight readable bytes. PSR wait loops use busy delays and may assert on timeout.

## Test/build signals
Build signals are successful compilation under DCE, DCN, SI, and secure-display configurations. Runtime signals include DMCU scratch state transitions, PSR enter/exit, fractional PWM enablement, EDID CEA acknowledgements, PHY lock mailbox completion, and no mailbox timeout assertions.
