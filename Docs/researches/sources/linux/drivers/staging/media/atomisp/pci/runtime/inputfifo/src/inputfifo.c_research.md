# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/inputfifo/src/inputfifo.c

## Purpose
This file serializes host-provided sample data into streaming-to-MIPI event tokens, adding frame/line markers, virtual channel IDs, MIPI format types, blanking cycles, and one- or two-pixel-per-clock payload tokens.

## Important APIs/data structures
Public functions implement the header contract. Internal state is `struct inputfifo_instance inputfifo_inst_admin[4]`, tracking channel ID, input format, two-ppc mode, streaming status, blanking, marker cycles, format type, and derived `inputfifo_mipi_data_type`. Helpers emit marker/data tokens through `_sh_css_fifo_snd()`.

## Control flow
Whole-frame send converts `atomisp_input_format` to MIPI format, derives special handling type, emits SOF, sends each line, then EOF. Incremental mode stores per-channel state at start, emits lines using that state, optionally sends embedded lines with a different format type, and clears streaming at end. Line send handles RGB and legacy YUV420 two-ppc exceptions.

## Dependencies
It depends on event FIFO send/readiness APIs, streaming-to-MIPI bit definitions, ISYS format conversion, HRT token types, assertions, and `udelay()`.

## Integration points
It integrates with the input system by presenting memory data as MIPI-like tokens and relies on ISYS format mapping from `runtime/isys/src/rx.c`.

## Risks
The source shows duplicated parameters in `inputfifo_send_line2()` calls/signature, so compile validation is critical. Busy-waiting on event FIFO readiness can stall if hardware/SP does not consume tokens. Channel index bounds are not enforced in `inputfifo_get_inst()`.

## Test/build signals
A build should catch the duplicated-parameter defects. Runtime tests should validate token streams for regular RAW, RGB two-ppc, YUV420 legacy, YUV420 odd-line width changes, embedded lines, and invalid channel handling.
