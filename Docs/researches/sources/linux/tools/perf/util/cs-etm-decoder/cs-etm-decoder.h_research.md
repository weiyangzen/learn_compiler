# Research: sources/linux/tools/perf/util/cs-etm-decoder/cs-etm-decoder.h

## Purpose
Declares the CS-ETM decoder interface and trace parameter structures shared with the OpenCSD-backed implementation.

## Important APIs/data structures
Defines `cs_etm_mem_cb_type`, ETMv3/ETMv4/ETE trace parameter structs, `cs_etm_trace_params`, and `cs_etm_decoder_params`. Enumerates supported protocols and operations. Declares lifecycle, process, memory callback, packet dequeue, reset, and name APIs.

## Control flow
No implementation logic is present. The parameter structures guide decoder construction, while operation enum selects packet printing or full decode.

## Dependencies
Includes Linux types, OpenCSD interface types, and stdio. Forward declares decoder, packet, packet queue, and ETM queue types.

## Integration points
Used by CS-ETM processing code to configure decoders per CPU/trace id and to bridge OpenCSD memory access back into perf's address space lookup.

## Risks
Protocol enum values are intentionally aligned with OpenCSD, so renumbering would break integration. `mem_acc_cb` is part of params but callback registration is also exposed separately, so callers must follow implementation expectations.

## Test/build signals
Compile with OpenCSD API versions used by perf. Runtime tests should validate all protocol parameter mappings and operation modes.
