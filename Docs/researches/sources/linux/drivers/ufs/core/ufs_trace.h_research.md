# Research: sources/linux/drivers/ufs/core/ufs_trace.h

## Purpose
`ufs_trace.h` defines the UFS tracepoint set for clock gating/scaling, background operations, power-management profiling, SCSI command flow, UIC commands, UPIU payloads, and exception events.

## Important APIs/Data Structures
- Trace system name: `ufs`.
- Symbolic mapping macros: `str_opcode`, `UFS_LINK_STATES`, `UFS_PWR_MODES`, `UFSCHD_CLK_GATING_STATES`, `UFS_CMD_TRACE_STRINGS`, and `UFS_CMD_TRACE_TSF_TYPES`.
- Tracepoints include `ufshcd_clk_gating`, `ufshcd_clk_scaling`, `ufshcd_auto_bkops_state`, `ufshcd_profile_*`, suspend/resume/init templates, `ufshcd_command`, `ufshcd_uic_command`, `ufshcd_upiu`, and `ufshcd_exception_event`.

## Control Flow
The header uses Linux tracepoint macros to declare event payloads, assignment code, and print formats. It exports enum values to tracing tools with `TRACE_DEFINE_ENUM`, then includes `trace/define_trace.h` outside the include guard to generate trace definitions.

## Dependencies
Depends on `<linux/tracepoint.h>`, UFS core enums from `<ufs/ufs.h>`, and local enum definitions in `ufs_trace_types.h`. Trace include path points back to `../../drivers/ufs/core`.

## Integration Points
UFS core source files include this header when emitting trace events for command lifecycle, power management, UIC activity, and exception status. Userspace tracing tools consume the symbolic fields and print formats.

## Risks
Tracepoint ABI and field names are consumed by tooling, so renaming fields or changing enum mappings can break scripts. UPIU tracing copies fixed-size header/TSF buffers, so callers must pass valid pointers with enough data.

## Test/Build Signals
Build with tracing enabled and verify trace event generation compiles once despite multiple include patterns. Runtime signals are entries under tracing events for `ufs:*` and meaningful output during I/O, PM transitions, UIC commands, and exception events.
