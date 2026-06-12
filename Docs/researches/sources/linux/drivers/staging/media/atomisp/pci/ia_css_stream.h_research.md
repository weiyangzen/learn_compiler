# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_stream.h

## Purpose
This private stream header defines the internal CSS stream object and helper APIs used behind the public stream interface.

## Important APIs/Data Structures
`struct ia_css_stream` stores public config/info, CSI RX config, pipe array, continuous-capture state, ISP parameter stores, and start/stop flags. Helper APIs locate binaries for shading, DVS, and 3A; compute input bits per pixel; set binning; invalidate parameters; retrieve tables/coefficients; and initialize/uninitialize stream ISP parameters.

## Control Flow
Public stream creation populates this object, attaches pipes, and initializes ISP parameters. Runtime paths use helpers to find the right binary for statistics, shading, and DVS coefficient access. Teardown uninitializes parameter storage and releases associated pipes.

## Dependencies
It depends on `type_support.h`, `system_local.h`, `input_system.h`, `ia_css_types.h`, and `ia_css_stream_public.h`.

## Integration Points
Pipe creation and stream APIs use this private structure as the shared state connecting input-system setup, pipeline binaries, and parameter configuration.

## Risks
The stream owns arrays of pipe pointers and parameter stores, so lifecycle ordering is important. Continuous capture flags and copy-preview state are platform-specific and can diverge from public config if not updated together.

## Test/Build Signals
Build validates private input-system types. Runtime signals include stream create/start/stop/unload, continuous capture buffer handling, and correct statistics binary selection.
