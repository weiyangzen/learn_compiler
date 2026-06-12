# Research: sources/linux/drivers/media/platform/qcom/iris/iris_instance.h

## Purpose
`iris_instance.h` defines the per-session state for an Iris video encoder or decoder instance. It is the main structure shared across V4L2 ioctls, controls, buffer management, HFI commands, and HFI responses.

## Important APIs/data structures
It defines default dimensions, output and capture format enums, `struct iris_fmt`, and `struct iris_inst`. `struct iris_inst` stores list linkage, parent core, firmware session ID, queue and instance locks, V4L2 file handle, source/destination formats, control handler, encoder/decoder domain, crop/compose rectangles, completions, flush counters, firmware caps, buffer lists, state/sub-state, power/interconnect data, v4l2-m2m context, sequence counters, timestamp metadata, codec, drain/last-buffer status, rates, rate-control type, and encoder raw/scale dimensions.

## Control flow
The instance begins deinitialized, is attached to `core->instances`, gets formats and controls, opens an HFI session, streams input/output planes, transitions through drain/DRC/pause sub-states, and finally closes and releases buffers. The fields in this header are the shared state read and mutated along that lifecycle.

## Dependencies
It includes V4L2 controls, `iris_buffer.h`, `iris_core.h`, and `iris_utils.h`.

## Integration points
All listed files depend on this structure: buffer code uses `buffers[]` and metadata, controls use `fw_caps`, HFI command code reads formats/codec/domain/session ID, and response code updates state, formats, crop, caps, and buffer completions.

## Risks
This is a high-contention object. `ctx_q_lock` and `lock` serve different paths, so new fields need clear locking rules. Many fields are interpreted differently for encoder and decoder, especially source/destination formats and port mapping.

## Test/build signals
Signals include stable open/close, concurrent queue and response handling without races, correct sequence counters, correct format/crop updates after source change, and valid control state before and during streaming.
