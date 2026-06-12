# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/dcn401/dcn401_dsc.c

## Purpose
This file implements the DCN4.01 DSC hardware backend. It shares DSC preparation and PPS packing helpers with DCN20 but provides a DCN401-specific object, capability callback, register write sequence, readback fields, disconnect wait condition, and FGCg control.

## Important APIs/Data Structures
Public APIs include `dsc401_construct`, `dsc401_read_state`, `dsc401_validate_stream`, `dsc401_set_config`, `dsc401_enable`, `dsc401_disable`, `dsc401_disconnect`, `dsc401_wait_disconnect_pending_clear`, and `dsc401_set_fgcg`. The local `dcn401_dsc_funcs` uses DCN401 functions plus shared `dsc2_get_packed_pps` and `dsc2_read_reg_state`.

## Control Flow
Construction binds the DCN401 register tables and function table. Configuration calls `dsc_prepare_config`, logs PPS content, and writes DSCCIF, DSCC, PPS, interrupt-control, output-buffer, and forwarding registers. Enable/disable mirrors the DCN20 pipe-protection checks but uses DCN401 register naming. Disconnect waits on `DSCRM_DSC_FORWARD_EN_STATUS` to clear.

## Dependencies
It depends on DRM DSC helpers, `reg_helper`, `dcn401_dsc.h`, `dscc_types.h`, `rc_calc.h`, and the shared DCN20 DSC preparation helpers.

## Integration Points
Generic DSC policy code reaches it through `struct dsc_funcs`. Shared PPS preparation keeps DCN401 behavior aligned with earlier generations while the register layer reflects DCN4.01 interrupt and buffer-model naming.

## Risks
DCN401 has many fields renamed from DCN20; mixing shared `dsc_reg_values` with distinct register programming can cause omissions. The wait condition differs from DCN20, so disconnect sequencing must be validated on hardware. The max image width remains 5184.

## Test/Build Signals
Build signals include all DCN401 field names resolving in generated headers. Runtime tests should cover PPS register writes, readback state extension fields, enable on a clean and already-routed block, disconnect wait completion, and FGCg toggling.
