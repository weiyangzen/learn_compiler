# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_trace.h

## Purpose
Trace event declarations for selected mt76x02 MAC/MMIO events. It defines structured trace output for TX status polling/fetch, TX completion, and IRQ handling.

## Important APIs/Data Structures
Important declarations are `DECLARE_EVENT_CLASS(dev_evt)`, `DEFINE_EVENT(dev_evt, mac_txstat_poll)`, `TRACE_EVENT(mac_txstat_fetch)`, `TRACE_EVENT(mac_txdone)`, and `TRACE_EVENT(dev_irq)`.

## Control Flow
No normal driver control flow. At compile time it declares tracepoint formats; at runtime callers pass device pointers/status fields and the trace subsystem records formatted values when tracing is enabled.

## Dependencies
Depends on Linux tracepoint headers, `mt76_trace.h`, `mt76x02.h`, and generated include path `<trace/define_trace.h>` outside the header guard.

## Integration Points
Called from shared MAC TX status handling and MMIO IRQ handling. Useful for debugging stuck TX status FIFO, packet IDs, WCIDs, and interrupt mask/source behavior.

## Risks
Tracepoint field changes can break tooling expectations. The header must maintain the standard trace include pattern to avoid missing definitions or recursive inclusion errors.

## Test/Build Signals
Build signal is successful trace generation with `mt76x02_trace.c`. Runtime signal is visible events in tracing tools when mt76x02 traffic/IRQs occur.
