# Research: sources/linux/drivers/net/wireless/mediatek/mt7601u/trace.h

## Purpose
This header declares MT7601U trace events for register access, USB URBs, vendor requests, MCU commands, EEPROM/RF/BBP access, temperature/frequency calibration, RX/TX frames, TX status, DMA aggregation, and key setup.

## Important APIs/data structures
- Shared event classes include `dev_reg_evtu`, `dev_rf_reg_evt`, `dev_bbp_reg_evt`, and `dev_simple_evt`.
- Trace events include `reg_read`, `reg_write`, `mt_submit_urb`, `mt_mcu_msg_send`, `mt_vend_req`, `ee_read`, `rf_read`, `rf_write`, `bbp_read`, `bbp_write`, `mt_rx`, `mt_tx`, `mt_tx_status`, and key events.
- `trace_mt_submit_urb_sync()` constructs a temporary URB-like object for synchronous bulk message tracing.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` are set so `trace/define_trace.h` can generate definitions.

## Control flow
The header has no independent runtime flow. When tracing is enabled, call sites in USB, MCU, PHY, TX, RX, EEPROM, and key code populate event fields through `TP_fast_assign()` and emit formatted records through `TP_printk()`.

## Dependencies
It depends on Linux tracepoint infrastructure and local `mt7601u.h` and `mac.h` types. The RX/TX trace events reference full descriptor structs, so those definitions must be available at inclusion.

## Integration points
This is the observability surface for the MT7601U driver. Debugging firmware boot, command transport, register programming, TX status, RX parsing, and calibration behavior all depends on these trace events.

## Risks
Trace event field layouts must remain consistent with the structures they copy. Direct pointer casts like reading the first skb word in MCU tracing assume alignment and descriptor presence. Adding trace events with large copied structures can increase overhead when enabled.

## Test/build signals
Kernel tracepoint generation should compile through `trace.c`. Runtime signals include events appearing under the `mt7601u` trace system and matching expected register, URB, and TX/RX activity when traffic is generated.
