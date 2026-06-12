# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_stream_public.h

## Purpose
This public header defines CSS stream configuration and control APIs, tying input sources to one or more image pipes.

## Important APIs/Data Structures
`enum ia_css_input_mode` is firmware ABI. `struct ia_css_stream_config` describes input source, virtual channel, ISYS substreams, input format/resolution, binning, online/continuous behavior, RAW buffer counts, metadata, and RAW buffer locking. APIs create/destroy/start/stop streams, query format/info/state, set buffer depth, capture frames, feed test FIFO input, update ISP config, manage continuous frames, unlock RAW buffers, and toggle capture-pipe digital zoom.

## Control Flow
Typical flow is defaults, fill stream config, create pipes, create stream with pipes, start stream, queue buffers through pipes, optionally configure capture or ISP parameters, stop/unload, and destroy. FIFO testing uses explicit start-line-end input calls.

## Dependencies
It depends on `ia_css_types.h`, `ia_css_pipe_public.h`, `ia_css_metadata.h`, `ia_css_prbs.h`, and `ia_css_input_port.h`.

## Integration Points
This is the main host-facing control surface used by the atomisp driver. It bridges sensor/MIPI/TPG/PRBS/memory input, pipe scheduling, firmware events, RAW continuous capture, and ISP parameter updates.

## Risks
`enum ia_css_input_mode` must not change because it is firmware ABI. Many fields are deprecated or platform-specific, so callers can form unsupported combinations. Continuous capture and RAW buffer locking require careful ownership to avoid leaks or stuck buffers.

## Test/Build Signals
Build validates the public API surface. Runtime signals include stream lifecycle success, correct sensor and test input modes, continuous capture behavior, metadata delivery, and ISP config changes while streaming.
