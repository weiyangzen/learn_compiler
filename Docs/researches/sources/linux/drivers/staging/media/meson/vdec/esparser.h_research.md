# Research: sources/linux/drivers/staging/media/meson/vdec/esparser.h

## Purpose
This header declares the public ESParser interface used by the Meson VDEC core and codecs.

## Important APIs/Data Structures
- `esparser_init()` acquires parser IRQ and reset resources.
- `esparser_power_up()` resets/configures parser hardware for a session.
- `esparser_queue_eos()` writes a codec-specific EOS sequence into the parser.
- `esparser_queue_all_src()` is the workqueue handler that drains queued source buffers into the parser.
- `ESPARSER_MIN_PACKET_SIZE` defines the minimum packet size as 4 KiB.

## Control Flow
The header only declares functions. Runtime flow is implemented in `esparser.c`: init during probe, power-up during stream start, work-handler scheduling during mem2mem jobs, and EOS queueing during drain paths.

## Dependencies
It includes `linux/platform_device.h` and the shared `vdec.h` types. Callers need workqueue and session/core structures.

## Integration Points
`vdec_probe()` calls initialization, stream startup calls power-up, mem2mem device-run schedules `esparser_queue_all_src()`, and codec/core shutdown can call `esparser_queue_eos()` when a codec provides an EOS sequence.

## Risks
Consumers must preserve the single-session assumption implied by the implementation. The 4 KiB minimum packet size is hardware-specific and must match parser behavior.

## Test/Build Signals
Successful build shows VDEC core can include and link the parser functions. Runtime parser IRQs and source-buffer draining validate the declarations against implementation.
