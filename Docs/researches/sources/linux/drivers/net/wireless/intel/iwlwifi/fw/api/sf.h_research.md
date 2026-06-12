# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/sf.h

## Purpose

`sf.h` defines the Smart FIFO firmware configuration ABI. Smart FIFO controls RX FIFO buffering behavior and timeout policies so firmware can balance latency, power, and receive buffering under different traffic scenarios.

## Important APIs and Data Structures

- `iwl_sf_state` defines Smart FIFO operating states: disabled, long-delay enabled, and full enabled.
- `iwl_sf_scenario` enumerates traffic scenarios such as single unicast, aggregated unicast, multicast, block-ack, and TX retry.
- Constants such as `SF_W_MARK_SISO`, `SF_W_MARK_MIMO2`, `SF_W_MARK_MIMO3`, `SF_W_MARK_LEGACY`, and `SF_W_MARK_SCAN` provide default watermarks.
- Default and BSS-specific timer constants define aging and idle timeout values for each scenario, with values aligned to 32 microsecond units.
- `SF_CFG_DUMMY_NOTIF_OFF` is a configuration flag controlling dummy notifications.
- `iwl_sf_cfg_cmd` is the firmware command payload, with the state, per-scenario watermark array, long-delay timeout matrix, and full-on timeout matrix.

## Control Flow

Driver code chooses a Smart FIFO state and scenario-dependent watermarks/timeouts based on operating mode, traffic type, scan activity, and power policy. It then sends `iwl_sf_cfg_cmd` to firmware. Firmware uses the command as policy input while receiving frames; this header does not define notifications or responses.

## Dependencies

The file depends on common kernel types and `BIT()`. It is otherwise standalone, but its command is integrated through the broader firmware command group definitions outside this file.

## Integration Points

Smart FIFO configuration connects to power management, RX buffering, scan behavior, association state, and latency tuning. Watermark selection depends on antenna/MIMO mode and traffic scenario, so it indirectly interacts with PHY configuration, RX path latency, and firmware power-save state.

## Risks

Timer units and array dimensions are the main hazards. The command has two transient states and two timeout types, so mismatched indexing by scenario/state/timeout type can program the wrong buffering behavior. Too-low watermarks can increase latency or underrun-like pressure; too-high watermarks can reduce power savings or increase memory pressure.

## Test and Build Signals

Build validation should catch array dimension mismatches in `iwl_sf_cfg_cmd` users. Runtime signals include successful firmware acceptance of Smart FIFO commands, stable RX during single unicast, aggregation, multicast, BA, retry, and scan scenarios, and no regressions in power-save latency or beacon/data reception.
