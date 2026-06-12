# Research: sources/linux/sound/soc/sof/imx/imx-common.c

## Purpose
Implements shared SOF operations for i.MX DSP platforms: IPC mailbox handling, panic dumps, power management, memory resource mapping, IPC-device setup, clock/domain handling, and the common ops template.

## Important APIs/Data Structures
Exports `imx8_dump()` and `sof_imx_ops`. Uses `struct imx_common_data`, `struct imx_chip_info`, `struct imx_chip_ops`, `struct imx_dsp_ipc`, SOF mailbox helpers, and Xtensa oops structures.

## Control Flow
Probe creates an `imx-dsp` platform device, binds reserved DMA memory if needed, obtains the IPC handle, maps named memory regions, attaches power domains, enables clocks, installs IPC callbacks, sets mailbox metadata, then calls chip-specific probe. IPC request handling checks optional panic code then dispatches SOF messages. Suspend/resume toggles core, IPC channels, clocks, and SOF power state.

## Dependencies
Depends on NXP i.MX DSP firmware IPC, OF resources/reserved memory, PM domains, clocks, SOF OF ops, and SOF generic block/mailbox helpers.

## Integration Points
Platform files copy `sof_imx_ops` and install DAIs and chip ops for i.MX8/i.MX9.

## Risks
Resource names must match chip memory declarations and devicetree. IPC handle acquisition can defer probe.

## Test/Build Signals
Successful probe maps memory, enables clocks, creates IPC channels, and boots firmware through chip-specific kick/reset operations.
