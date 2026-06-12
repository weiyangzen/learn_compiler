# Research: sources/linux/drivers/soundwire/qcom.c

## Purpose
`qcom.c` implements the Qualcomm SoundWire controller driver. It supports several hardware versions, command FIFO transfers, auto-enumeration, interrupt handling, port programming, PDM-oriented ASoC DAI registration, runtime PM clock-stop handling, optional SLIMbus/AHB access, and debugfs register dumping.

## Important APIs and Data Structures
- `struct qcom_swrm_ctrl` is the controller runtime: SoundWire bus, regmap/MMIO accessors, register layout, IRQs, clocks, completions, port config, stream pointers, slave status, FIFO depth, and PM flags.
- `struct qcom_swrm_data` and version-specific register-layout arrays describe default frame shape and register offsets.
- `qcom_swrm_ops` supplies SoundWire master ops for property reading, message transfer, and pre-bank-switch programming.
- `qcom_swrm_port_ops` supplies master port parameter, transport, and channel-enable callbacks.
- `qcom_swrm_probe()` and `qcom_swrm_remove()` implement the platform-driver lifecycle.
- `qcom_swrm_pdm_dai_ops` integrates controller ports with ASoC streams.

## Control Flow
Probe selects MMIO or AHB/regmap access based on parent bus, gets optional reset, IRQs, clock, initializes locks/completions, installs SoundWire ops, reads port configuration from device tree and hardware capability registers, initializes bus parameters and properties, requests IRQs, registers the SoundWire master, initializes hardware, waits briefly for enumeration, registers DAIs, enables runtime PM, and optionally creates debugfs.

Command transfers go through `qcom_swrm_xfer_msg()`. Reads issue one-byte FIFO read commands, wait for read FIFO data, match command IDs with retry/flush handling, and return the byte. Writes pack each byte into FIFO write commands; broadcast writes wait for a special-command completion.

Interrupt handling reads masked status in a loop, processes slave alerts, new/changed enumeration status, FIFO errors, command errors, broadcast completion, bus reset/clock stop notifications, and command ignored events, then clears status and repeats until no masked interrupts remain. Enumeration reads hardware device IDs, compares them with existing bus slaves, assigns device numbers, adds unknown slaves, and completes enumeration.

Stream setup allocates master ports for each slave runtime, fills SoundWire stream config, and delegates common stream state transitions to `stream.c`. Runtime suspend waits for FIFO drain, masks bus-clash IRQ, prepares and enters SoundWire clock stop when supported, disables the interface clock, and enables wake IRQ. Runtime resume disables wake IRQ, enables clocks, either resets/reinitializes when clock stop is unsupported by a slave or restarts clock and exits bus clock stop.

## Dependencies
The driver depends on platform device/OF matching, clocks, resets, regmap for SLIMbus parent access, runtime PM, wake IRQ support, ASoC, SoundWire core/bus/stream APIs, and MIPI frame row/column helpers from `stream.c`.

## Integration Points
- Registered as platform driver `qcom-soundwire` with compatible strings for v1.3.0 through v3.1.0.
- `sdw_bus_master_add()` registers the bus and triggers common slave discovery/status handling.
- SoundWire stream core calls `qcom_swrm_compute_params()` and port ops during prepare/enable/deprepare.
- ASoC DAIs store/retrieve `sdw_stream_runtime` pointers in `ctrl->sruntime`.
- Device tree provides per-port transport properties through `qcom,ports-*` arrays.

## Risks
- `qcom_swrm_stream_alloc_ports()` calls `sdw_stream_add_master()` but ignores its return value, so allocation can appear successful after a failed common-stream add.
- Port allocation checks `pn > maxport`; if `pn == maxport`, indexing can exceed the valid allocated range depending on `nports`.
- FIFO command ID retry/flush paths are timing-sensitive and only support one-byte reads.
- `clock_stop_not_supported` is set during enumeration based on slave properties and influences global PM policy; late or changed slaves may alter behavior unexpectedly.
- Device tree port arrays must all align with hardware-reported port counts; mismatch only logs for din/dout overrides.

## Test and Build Signals
Build should cover OF platform, regmap, optional SLIMbus reachability, PM runtime, and debugfs. Runtime signals include successful frame generator enable, enumeration completion, readable controller version, registered DAIs, working one-byte SoundWire reads/writes, interrupt handling for slave attach/alert, and runtime suspend/resume with and without clock-stop support. Stream tests should verify PDM playback/capture, multi-master filtering by bus ID, and cleanup after `hw_free`.
