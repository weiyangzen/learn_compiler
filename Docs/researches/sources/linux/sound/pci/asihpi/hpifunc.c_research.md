# Research: sources/linux/sound/pci/asihpi/hpifunc.c

## Purpose

`hpifunc.c` is the high-level AudioScience HPI convenience API used by ALSA-side kernel code and related in-kernel users. It converts typed C function calls into initialized `struct hpi_message` and `struct hpi_response` transactions, sends them through `hpi_send_recv()`, and copies response fields back into caller-provided outputs.

## Important APIs and Data Structures

The file defines HPI handle packing through `struct hpi_handle`, `union handle_word`, `hpi_indexes_to_handle()`, `hpi_handle_to_indexes()`, and `hpi_handle_object()`. Format conversion helpers include `hpi_format_to_msg()`, `hpi_msg_to_format()`, `hpi_format_create()`, and `hpi_stream_response_to_legacy()`. Public wrappers cover subsystem, adapter, stream, mixer, and control families: `hpi_subsys_*`, `hpi_adapter_*`, `hpi_outstream_*`, `hpi_instream_*`, `hpi_mixer_*`, and many control-specific functions such as AES/EBU, Cobranet, compander, level, meter, sample clock, tuner, PAD, volume, and VOX helpers.

## Control Flow

Most functions initialize a message/response pair with `hpi_init_message_response()`, decode a handle into adapter/object indexes when needed, fill one union branch in `hm.u`, call `hpi_send_recv()`, and translate selected `hr.u` fields back to outputs. Open helpers synthesize handles after successful HPI open responses. Query helpers typically return HPI errors while leaving data in caller buffers only after the lower layer populates the response.

## Dependencies

This file depends on `hpi_internal.h` for object/function constants and message layouts, `hpimsginit.h` for initialization, `hpidebug.h` for diagnostics, and the exported `hpi_send_recv()` lower-layer entry point from the ASI HPI ioctl/message layer.

## Integration Points

It is the ergonomic API surface for kernel callers that do not want to manually build HPI messages. It integrates with `hpioctl.c` through `hpi_send_recv()`, with `hpimsgx.c` for cached open/close semantics, and with hardware-specific HPI handlers selected by the message layer.

## Risks

The packed handle bitfields are ABI-sensitive and depend on field widths matching HPI expectations. Many functions trust non-null output pointers and valid handles. Message union field selection must match the object/function pair exactly; a mismatch can silently send malformed device commands. The large number of thin wrappers also makes copy/paste errors likely in rarely used controls.

## Test and Build Signals

Build signals are successful compilation with the ASI HPI driver and no prototype drift against `hpi_internal.h`. Runtime signals include correct adapter enumeration, stream open/read/write/start/stop, mixer/control operations returning expected HPI errors, and no invalid-handle or response-size failures when exercised through ALSA and ioctl callers.
