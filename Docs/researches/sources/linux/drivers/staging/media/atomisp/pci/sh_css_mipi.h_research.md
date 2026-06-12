# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_mipi.h

## Purpose
`sh_css_mipi.h` declares private MIPI buffer lifecycle helpers for CSS stream/pipe setup.

## Important APIs/Data Structures
The declared APIs are `mipi_init()`, `allocate_mipi_frames(struct ia_css_pipe *, struct ia_css_stream_info *)`, `free_mipi_frames(struct ia_css_pipe *)`, and `send_mipi_frames(struct ia_css_pipe *)`. No local structs are defined.

## Control Flow
There is no implementation control flow. The expected lifecycle is initialize per-port state, allocate buffers for buffered sensor streams, send handles to SP when needed, and free buffers during stream/pipe teardown.

## Dependencies
The header includes CSS error, type, and stream-public headers for `struct ia_css_pipe`, `struct ia_css_stream_info`, and stream configuration types.

## Integration Points
Stream setup and teardown code include this header to coordinate MIPI buffer ownership with SP firmware. Its implementation uses global CSS state and host-to-SP event queues.

## Risks
The header does not expose ownership rules or reference-count behavior, so callers must know the implementation contract. Passing `NULL` to `free_mipi_frames()` has special "free all" behavior in the implementation but is not documented here.

## Test/Build Signals
Build signals are successful use from stream setup code. Runtime signals should verify init, per-port allocation, SP handoff, and both single-pipe and global-free teardown.
