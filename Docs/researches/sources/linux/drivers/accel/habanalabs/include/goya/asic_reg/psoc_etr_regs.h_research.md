# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/psoc_etr_regs.h

## Purpose
This header maps the pSOC Embedded Trace Router/Receiver style block labeled `ETR`. The register set matches an ARM CoreSight-like trace sink with ring-buffer pointers, formatter/flush controls, integration-test registers, and peripheral identification words.

## Important APIs/Data Structures
The `mmPSOC_ETR_*` namespace includes runtime buffer control registers such as `RSZ`, `STS`, `RRD`, `RRP`, `RWP`, `TRG`, `CTL`, `RWD`, `MODE`, buffer watermark and level registers, AXI control and base-address registers, formatter/flush registers `FFSR` and `FFCR`, integration test registers under `IT*`, lock access/status (`LAR`, `LSR`), claim tags, authentication status, and the `DEVID`, `DEVTYPE`, `PERIPHID*`, and `COMPID*` identity registers.

## Control Flow
The block implies a trace-capture lifecycle. Software chooses a mode and buffer size/base, enables the sink through `CTL`, monitors write/read pointers and buffer levels while trace is active, and uses formatter/flush controls when stopping capture or draining data. Debug tooling can also unlock the block, run integration-test paths, and read peripheral IDs to confirm the expected CoreSight component.

## Dependencies
This header depends on trace-producing blocks elsewhere in the SoC and on debug or firmware code that understands CoreSight ETR semantics. The presence of AXI control and DBA registers means it also depends on a valid memory target for trace output.

## Integration Points
The ETR integrates with system tracing, postmortem diagnostics, and bring-up debug. Buffer pointer registers connect it to a reserved memory region, while lock and identification registers integrate with generic CoreSight discovery and management code if such infrastructure exists in the driver stack.

## Risks
Pointer and mode misconfiguration can overwrite memory or discard trace data. Because the file includes both live control registers and CoreSight lock/integration registers, unrestricted access from ordinary runtime code could interfere with debug sessions. The trace buffer path also risks partial reads if software ignores formatter flush state before consuming data.

## Test/Build Signals
Build-time signal is only macro availability. Runtime confidence comes from correct device IDs, successful unlock/lock behavior, monotonically changing read/write pointers when trace is enabled, valid formatter status during stop/drain, and trace data appearing in the programmed output buffer.
