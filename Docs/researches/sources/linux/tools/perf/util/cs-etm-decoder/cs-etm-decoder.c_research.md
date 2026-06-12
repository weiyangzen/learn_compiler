# Research: sources/linux/tools/perf/util/cs-etm-decoder/cs-etm-decoder.c

## Purpose
Wraps OpenCSD for CoreSight ETM/PTM/ETE decoding, packet printing, memory callbacks, timestamp estimation, and packet queue buffering.

## Important APIs/data structures
Exports decoder lifecycle, reset, data processing, memory callback registration, packet dequeue, and decoder-name lookup. Internal `struct cs_etm_decoder` stores OpenCSD decode tree, callback context, previous datapath response, printer, and active decoder name.

## Control flow
Creation builds an OpenCSD decode tree from formatting flags, initializes logging, then creates one decoder per trace parameter. Decode mode installs a generic trace element callback that converts OpenCSD elements into perf packet queue entries; print mode installs protocol printers. Processing alternates between data and flush operations based on prior WAIT/CONT responses and stops when packet buffers need draining.

## Dependencies
Depends on OpenCSD C API, CoreSight PMU UAPI, `cs-etm.h`, packet queues and queue helpers, debug logging, Linux list/zalloc/err, and generated trace element types.

## Integration points
Used by CS-ETM auxtrace processing to decode AUX buffers into range, discontinuity, exception, exception return, timestamp, and context events consumed by perf synthesis.

## Risks
Ring-buffer head/tail semantics intentionally increment before use. Packet buffer overflow returns fatal system errors or WAIT. Timestamp handling estimates instruction timing and must avoid underflow or zero timestamp confusion. The source shows duplicated reset calls in context handling and an extra brace after logger initialization, which are important build signals for this subset.

## Test/build signals
Build requires OpenCSD headers and compatible feature macros. Tests should cover ETMv3, PTM, ETMv4i, ETE configs, formatted/unformatted streams, memory callback failures, WAIT/flush behavior, timestamp conversion, packet queue wraparound, and print mode.
