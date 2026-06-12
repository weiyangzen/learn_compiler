# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/mt7615_trace.h

## Purpose
`mt7615_trace.h` declares MT7615-specific Linux tracepoints. The listed file currently defines a reusable device/token event class and the `mac_tx_free` event used for observing TX token/free activity.

## Important APIs/Data Structures
- `TRACE_SYSTEM mt7615` names the trace subsystem.
- `DEV_ENTRY`, `DEV_ASSIGN`, and related print macros capture the wiphy name from an `mt7615_dev`.
- `TOKEN_ENTRY`, `TOKEN_ASSIGN`, and related print macros capture a TX token.
- `DECLARE_EVENT_CLASS(dev_token, ...)` creates the common trace event shape.
- `DEFINE_EVENT(dev_token, mac_tx_free, ...)` instantiates the actual event.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` configure Linux trace generation for this local header.

## Control Flow
The header is consumed twice by the Linux tracepoint machinery: normal inclusion provides declarations, and inclusion with `CREATE_TRACE_POINTS` from `trace.c` emits definitions. Event call sites pass `struct mt7615_dev *` and a token; the trace fast-assign block copies the wiphy name and token into the trace buffer.

## Dependencies
- Includes `<linux/tracepoint.h>` and local `mt7615.h`.
- Uses `wiphy_name(mt76_hw(dev)->wiphy)` to identify the wireless device.
- Requires `trace.c` to define `CREATE_TRACE_POINTS` exactly once for this subsystem.

## Integration Points
- MAC/TX code can call `trace_mac_tx_free()` after including this trace header or generated trace declarations.
- The event is visible through the kernel tracing infrastructure under the `mt7615` trace system.
- Token values correlate with mt76 token allocation/free paths in PCI and shared Connac TX completion.

## Risks
- Trace headers are sensitive to include guards and `TRACE_HEADER_MULTI_READ`; changing the guard pattern can break trace generation.
- Capturing `wiphy_name` assumes the device and wiphy remain valid at the call site.
- Adding fields changes trace ABI expected by scripts consuming this tracepoint.

## Test/Build Signals
- Kernel build will fail if trace macros are malformed or `trace.c` does not instantiate the event correctly.
- Runtime validation is enabling `mt7615:mac_tx_free` in ftrace/tracefs and confirming token values appear during TX completion.
