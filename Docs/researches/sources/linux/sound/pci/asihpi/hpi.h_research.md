# Research: sources/linux/sound/pci/asihpi/hpi.h

## Purpose

This header defines the public AudioScience Hardware Programming Interface used by the ASIHPI driver and its lower-level support objects. It provides HPI constants, enums, data structures, limits, error codes, and function prototypes for adapter management, streams, mixer controls, clocking, tuner/AES/EBU/PAD features, host buffers, grouping, and utility format creation.

## Important APIs/data structures

- Format and stream enums define HPI audio formats such as PCM8/16/24/32, MPEG layers, raw bitstream, and stream states like stopped, playing, recording, drained, and wait.
- Mixer topology enums define source nodes, destination nodes, and control types. These are consumed by `asihpi.c` to generate ALSA control names and choose translation handlers.
- Adapter property and mode enums describe card capabilities, channel counts, bus-master support, interval/update behavior, and operating modes.
- Control-specific enums cover tuner bands/modes/status bits, sample-clock sources, AES/EBU formats/errors, channel modes, mixer store commands, switch states, filters, async event sources, and error codes.
- Constants such as `HPI_MAX_ADAPTERS`, `HPI_MAX_STREAMS`, `HPI_MAX_CHANNELS`, `HPI_UNITS_PER_dB`, PAD string lengths, meter/gain ranges, and capability bits size array storage and ALSA conversion logic.
- `struct hpi_format` is the central stream format descriptor with sample rate, bit rate, attributes, mode, channels, and HPI format ID.
- `struct hpi_anc_frame` and `struct hpi_async_event` describe ancillary MPEG data and asynchronous notifications.
- Function prototypes cover subsystem, adapter, outstream, instream, mixer, volume, level, meter, channel mode, tuner, PAD, AES/EBU, mux, VOX, bitstream, sample clock, microphone, parametric EQ, compander, CobraNet, tone detector, silence detector, and format utility operations.

## Control flow

The header itself has no runtime control flow. It defines the ABI-like contract used by callers such as `asihpi.c`. Typical usage begins with subsystem/adapter discovery or PCI-side adapter probe, opens an adapter or stream, creates/query formats with `hpi_format_create()` and stream query APIs, starts/stops streams, polls stream info, enumerates mixer controls, opens specific controls, and reads or writes control-specific state. Most functions return a 16-bit HPI error code rather than Linux negative errno values, leaving the caller to translate or log failures.

## Dependencies

The header includes Linux integer types from `<linux/types.h>` and defines `HPI_BUILD_KERNEL_MODE`. It depends on sibling HPI implementation files to provide every declared function and on shared handle/message definitions outside this header for lower-level dispatch. In `asihpi.c`, enums and prototypes from this header are directly tied to ALSA PCM constraints, mixer control creation, and proc reporting.

## Integration points

- `asihpi.c` uses `struct hpi_format`, stream open/close/query/start/stop/read/write functions, adapter property functions, mixer enumeration functions, and control-specific APIs to expose ALSA PCM and mixer behavior.
- HPI node/control enum values must stay aligned with ASIHPI string tables and compile-time assertions in `asihpi.c`.
- Host-buffer allocation/free prototypes support bus-master DMA setup from ALSA runtime buffers.
- Grouping APIs support ALSA synchronized starts for linked streams.
- Error-code definitions define which failures are expected control-flow signals, such as invalid mixer index ending enumeration.

## Risks

- This header is broad and acts like a stable internal contract; changing enum values, limits, or structure layouts can break low-level HPI objects and ALSA translation code.
- Source and destination node `LAST_INDEX` values must be updated with corresponding string/debug tables or compile-time/runtime mismatches occur.
- Many APIs accept raw `u32` handles and pointers; callers must validate stream/control object type and buffer lifetime.
- HPI error returns are not Linux errno values, so mixing them directly with kernel error paths can invert or obscure failures.
- Public prototypes include features not necessarily translated by `asihpi.c`; unsupported controls may exist in hardware but be invisible or logged as untranslated.

## Test/build signals

- Build success requires all prototypes used by `asihpi.c` and sibling HPI objects to match their definitions.
- Compile-time assertions in `asihpi.c` verify selected enum ranges against local name tables for tuner bands and source/destination nodes.
- Runtime smoke signals include successful adapter info/property queries, stream format creation/query, stream open/start/stop, mixer enumeration, and control get/put operations.
- Header-level regressions usually appear as compile errors, unresolved symbols in the composite module, misnamed ALSA controls, failed mixer enumeration, or HPI error codes from previously valid stream/control operations.
