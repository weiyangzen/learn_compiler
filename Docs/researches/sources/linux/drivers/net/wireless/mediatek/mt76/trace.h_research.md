# Research: sources/linux/drivers/net/wireless/mediatek/mt76/trace.h

## Purpose
This header declares shared mt76 tracepoints for register reads/writes, device IRQ status, and MAC TX completion identifiers.

## Important APIs/Data Structures
It defines trace event classes `dev_reg_evt` and `dev_txid_evt`, concrete events `reg_rr`, `reg_wr`, `dev_irq`, and `mac_txdone`, and common trace field macros for wiphy name, register/value pairs, and WCID/packet IDs.

## Control Flow
The file is macro-driven. When included normally it declares tracepoints; when included by `trace.c` with `CREATE_TRACE_POINTS`, it emits definitions through `<trace/define_trace.h>`.

## Dependencies
Dependencies include Linux tracepoint APIs and `mt76.h` for `struct mt76_dev` and `dev->hw->wiphy`.

## Integration Points
Register accessors, interrupt handlers, SDIO code, and TX status paths can emit consistent trace records tied to the wiphy name.

## Risks
Trace headers require stable `TRACE_SYSTEM`, `TRACE_INCLUDE_PATH`, and `TRACE_INCLUDE_FILE` values. Field formatting must match stored entry types; otherwise trace output is misleading or build-time macro expansion fails.

## Test/Build Signals
Build of `trace.o` with `CFLAGS_trace.o := -I$(src)` is the main signal. Runtime validation is enabling ftrace/perf events and observing `mt76:reg_rr`, `mt76:reg_wr`, `mt76:dev_irq`, and `mt76:mac_txdone`.
