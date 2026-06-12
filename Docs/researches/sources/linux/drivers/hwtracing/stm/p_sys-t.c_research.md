# Research: sources/linux/drivers/hwtracing/stm/p_sys-t.c

## Purpose
This file implements the MIPI SyS-T STM framing protocol. It adds GUID, optional length, optional timestamps, clock sync packets, and special ftrace-compatible SBD encoding on top of STP transport.

## Important APIs/data structures
Important structures are `struct sys_t_policy_node`, which stores UUID and interval/options configured through configfs, and `struct sys_t_output`, which copies policy state into an assigned output. `sys_t_pdrv` registers protocol name `p_sys-t`, private policy size, policy attributes, output open/close callbacks, and write callback.

## Control flow
Policy node initialization generates a UUID. Configfs attributes allow UUID, length field, timestamp interval, and clock-sync interval updates. Output open copies policy state into per-output private memory. Each write optionally emits a clock sync frame, builds a SyS-T header, emits timestamped header and GUID, optional length and timestamp fields, then writes payload data and a FLAG. For ftrace sources, `sys_t_write_data()` transforms the first 64 bits into an SBD-compatible message ID and writes the remaining ftrace payload unchanged.

## Dependencies
The file depends on STM protocol registration, configfs attribute support from the STM policy layer, UUID helpers, kernel time/jiffies helpers, and STP packet writing through `stm_data_write()` and the hardware `packet` callback.

## Integration points
Configfs policy nodes created under a `p_sys-t` policy receive extra SyS-T attributes through `get_policy_node_type()`. STM core calls `output_open()` during channel assignment and `write()` for char/source writes. `ftrace.c` benefits from the source-type-specific SBD path.

## Risks
Per-output protocol state is copied at output open, so later configfs changes affect future assignments but not necessarily existing outputs. Timestamp and clock-sync intervals depend on jiffies. Ftrace payloads shorter than eight bytes are rejected. Receivers must understand SyS-T in addition to STP.

## Test/build signals
Runtime signals include successful `p_sys-t` registration, configfs policy nodes with UUID/length/timing attributes, writes producing SyS-T framed data, clock sync frames at configured intervals, and ftrace exports decoded as SBD.
