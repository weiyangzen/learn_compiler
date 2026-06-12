# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-devtrace-ucode.h

## Purpose
This trace header defines firmware microcode event-log tracepoints for continuous event entries and wrap markers.

## Important APIs/Data Structures
Tracepoints are `iwlwifi_dev_ucode_cont_event`, which records device name, event time, data, and event ID, and `iwlwifi_dev_ucode_wrap_event`, which records wrap count plus next and previous entry indexes.

## Control Flow
There is no control flow beyond tracepoint assignment. Firmware event-log dumping code emits continuous events for entries and wrap events when the event log wraps.

## Dependencies
It depends on Linux tracepoints and `DEV_ENTRY`/`DEV_ASSIGN` from `iwl-devtrace.h`.

## Integration Points
The tracepoints are included by `iwl-devtrace.h`, created by `iwl-devtrace.c`, and exported there for other iwlwifi modules to use during firmware event-log collection.

## Risks
Event-log trace data is only meaningful with firmware-specific event IDs and timestamps. High-volume event logs can generate large traces. The wrap marker must be emitted consistently for tools to reconstruct ring-buffer order.

## Test/Build Signals
Build with device tracing enabled. Runtime validation should dump firmware event logs, confirm continuous event records match firmware entries, and confirm wrap events appear when ring-buffer wrap metadata is present.
