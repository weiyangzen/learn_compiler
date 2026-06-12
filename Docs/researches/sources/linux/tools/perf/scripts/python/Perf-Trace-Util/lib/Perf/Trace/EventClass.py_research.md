# Research: sources/linux/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/EventClass.py

## Purpose

`EventClass.py` defines sample event classes used by Python perf scripts for generic events and Intel PEBS raw sample formats.

## Important APIs/Data Structures

Constants include `EVTYPE_GENERIC`, `EVTYPE_PEBS`, `EVTYPE_PEBS_LL`, and `EVTYPE_IBS`. `create_event()` chooses a class by raw-buffer length. Classes are `PerfEvent`, `PebsEvent`, and `PebsNHM`.

## Control Flow

`create_event()` returns a base `PerfEvent` for unknown sizes, `PebsEvent` for 144-byte PEBS buffers, and `PebsNHM` for 176-byte PEBS load-latency buffers. Constructors unpack fixed 64-bit fields using `struct.unpack()` and increment class counters.

## Dependencies

It uses Python `struct` and assumes Intel x86 PEBS raw buffer layouts.

## Integration Points

`event_analyzing_sample.py` imports this module, creates event objects from perf sample raw buffers, and writes selected fields into SQLite tables.

## Risks

Class selection by raw buffer length is heuristic. Buffer layouts are architecture and generation specific. Short or malformed raw buffers raise unpacking errors.

## Test/Build Signals

Run `event_analyzing_sample.py` on perf data with generic and PEBS load-latency samples; expected records should populate `gen_events` and `pebs_ll`.
