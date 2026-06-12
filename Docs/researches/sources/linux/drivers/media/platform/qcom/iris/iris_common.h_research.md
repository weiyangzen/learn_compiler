# Research: sources/linux/drivers/media/platform/qcom/iris/iris_common.h

## Purpose
`iris_common.h` declares shared stream, timestamp, and buffer-conversion helpers implemented by `iris_common.c`. It keeps higher-level V4L2/vb2 code independent from the implementation details of stream-on/off sequencing.

## Important APIs/data structures
The declared APIs are `iris_vb2_buffer_to_driver()`, `iris_set_ts_metadata()`, `iris_process_streamon_input()`, `iris_process_streamon_output()`, and `iris_session_streamoff()`. It forward-declares `struct iris_inst` and `struct iris_buffer`; the function signatures also use vb2/V4L2 types from included call sites.

## Control flow
The header is declarative. Its API separates three phases: mapping a queued vb2 buffer into driver metadata, storing timestamp metadata, and executing firmware-backed stream transitions for input, output, and streamoff.

## Dependencies
It relies on users including the appropriate V4L2/vb2 definitions before or alongside it. Implementation dependencies live in `iris_common.c`, especially instance state, controls, power, and HFI ops.

## Integration points
V4L2 queue and ioctl paths include this header to invoke common logic. Buffer completion in `iris_buffer.c` consumes timestamp metadata that is stored through this interface.

## Risks
Because these functions are shared by encoder and decoder paths, signature or semantic changes can alter both domains. The stream helpers are expected to preserve instance state invariants and firmware port ordering.

## Test/build signals
Build failures catch prototype drift. Runtime coverage should include STREAMON/STREAMOFF on both V4L2 planes, queueing buffers with timecode/timestamp-source flags, and DRC/drain scenarios.
