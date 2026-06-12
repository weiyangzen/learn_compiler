# Research: sources/linux/drivers/platform/x86/intel/telemetry/pltdrv.c

## Purpose
Implements the legacy Intel SoC Telemetry platform driver that configures PSS/IOSS telemetry events, reads event logs, and registers hardware operations with the telemetry core.

## Important APIs/Data Structures
`struct telemetry_plt_config` instances describe Apollo Lake and Gemini Lake event maps, SRAM event counts, and unit configuration. `struct telem_ssram_region` describes SSRAM mappings. `telm_pltops` provides raw/read eventlog and trace verbosity callbacks to `core.c`.

## Control Flow
Probe matches CPU data, sets platform config, maps telemetry resources, configures IOSS and PSS event collection, and calls `telemetry_set_pltdata()`. Event setup writes PSS telemetry control registers and sends IOSS P-Unit IPC commands to configure event ids and sampling. Read paths copy event logs from SSRAM or issue IOSS telemetry commands. Remove clears platform data.

## Dependencies
Uses platform driver infrastructure, x86 CPU matching, Intel P-Unit IPC, Broxton PMC resources, MMIO/SSRAM access, telemetry core structures, bitfield macros, and module init/exit.

## Integration Points
Registers platform ops consumed by `core.c` and `debugfs.c`. Depends on the PMC/P-Unit stack configured by `CONFIG_INTEL_TELEMETRY`.

## Risks
Event configuration is tightly bound to specific SoC event ids and SSRAM layout. IPC failures can leave IOSS telemetry partially configured. Trace verbosity writes manipulate control bits and must preserve unrelated register state.

## Test/Build Signals
Runtime signals include successful platform probe, debugfs telemetry data becoming available, PSS/IOSS eventlog reads, trace verbosity controls, and errors from P-Unit IPC or SSRAM read timeouts.
