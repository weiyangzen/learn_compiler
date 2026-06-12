# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_hwseq.c

## Purpose
This file implements DCN 3.0.2 power-gating controls for DPP, HUBP, and DSC domains. It maps instance numbers to generation-specific power-gate registers and waits for power FSM status.

## Important APIs/Data Structures
Exports are `dcn302_dpp_pg_control`, `dcn302_hubp_pg_control`, and `dcn302_dsc_pg_control`. They operate on `struct dce_hwseq`, instance indices, and a `power_on` boolean. Register helper macros use `hws->regs`, `hws->shifts`, and `hws->masks`.

## Control Flow
Each function derives `power_gate` and expected `pwr_status` from `power_on`, checks debug disable flags and register availability, switches on the instance, writes the corresponding domain power-gate bit, and waits for the matching PGFSM state. DSC control temporarily enables `DC_IP_REQUEST_CNTL.IP_REQUEST_EN` if needed and restores it afterward.

## Dependencies
The file depends on `dcn302_hwseq.h`, DCE HWSEQ definitions, `reg_helper.h`, and `dc.h`. It uses domain registers from the HWSEQ register table and `BREAK_TO_DEBUGGER` for invalid instances.

## Integration Points
`dcn302_init.c` installs these routines by first constructing the DCN30 table and then overriding private DPP/HUBP/DSC power-gating hooks.

## Risks
Instance-to-domain mapping is hardware-specific. Invalid indices break to debugger. If debug flags or absent registers suppress power gating, callers must still function with blocks forced on. Timeout waits can reveal stuck hardware or bad register mappings.

## Test/Build Signals
Build validates prototypes and register-field names. Runtime signals include DPP/HUBP/DSC power on/off on DCN302, debug flag behavior, and absence of PGFSM timeouts.
