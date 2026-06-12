# Research: sources/linux/include/uapi/linux/dvb/dmx.h

## Purpose
This header defines the DVB demultiplexer userspace API for filtering MPEG transport stream sections and PES streams, reading STC values, adding or removing PIDs, and using memory-mapped or exported demux buffers.

## Important APIs/data structures
`enum dmx_output`, `enum dmx_input`, and `enum dmx_ts_pes` select filter routing, data source, and PES role. `struct dmx_filter` holds 16-byte filter, mask, and mode arrays. `struct dmx_sct_filter_params` configures section filters with PID, filter bytes, timeout, and flags such as CRC checking, oneshot, and immediate start. `struct dmx_pes_filter_params` configures PES filtering.

Buffer APIs use `struct dmx_stc`, `struct dmx_buffer`, `struct dmx_requestbuffers`, and `struct dmx_exportbuffer`. Buffer flags report CRC discard, transport error indicator, packet counter mismatch, and discontinuities. Ioctls include start, stop, set filters, set buffer size, get PES PIDs, get STC, add/remove PID, request/query/export buffers, queue buffers, and dequeue buffers.

## Control flow
Userspace configures a section or PES filter, optionally starts it immediately, then reads from the demux, DVR, mmap buffer, or exported DMABUF path depending on output mode. For streaming buffer I/O, it requests buffers, queries mmap cookies, queues buffers by index, dequeues filled buffers with flags and counters, and can export buffers as dma-buf fds.

## Dependencies
The header includes `linux/types.h` and includes `<time.h>` for non-kernel builds. It depends on ioctl macros supplied by the including build environment and on DVB device nodes for runtime behavior.

## Integration points
It integrates with DVB frontend tuning, DVR devices, decoder devices, and newer dma-buf consumers through `DMX_EXPBUF`. The demux PID routing model connects transport stream input to section readers, PES decoders, and logical DVR multiplexing.

## Risks
PID, filter, and output combinations must be valid for the underlying hardware. Buffer APIs require reserved fields to remain zero and indices to be treated as stable cookies. Dropped transport packets can be signaled through buffer flags and monotonic counters, so applications that ignore them may silently process discontinuous streams.

## Test/build signals
Compile tests should cover userspace typedef compatibility. Runtime tests can set a section filter with CRC checking, start and stop it, query STC, add and remove PIDs, and run mmap buffer queue/dequeue paths while checking error flags and count monotonicity.
