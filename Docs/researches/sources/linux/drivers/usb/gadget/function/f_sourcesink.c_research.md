# Research: sources/linux/drivers/usb/gadget/function/f_sourcesink.c

## Purpose

`f_sourcesink.c` implements the USB gadget source/sink test function used by the zero gadget family. It continuously sources data to the host on IN endpoints and sinks data from the host on OUT endpoints, with optional data-pattern checking and optional isochronous endpoints for broader UDC and USB compliance testing.

## Important APIs/Data Structures

`struct f_sourcesink` contains the embedded `usb_function`, bulk and optional isochronous endpoint pointers, current alternate setting, and configfs-controlled parameters: data pattern, isochronous interval/maxpacket/mult/maxburst, bulk buffer length, bulk maxburst, and queue lengths.

The descriptor model has alternate setting 0 with two bulk endpoints and alternate setting 1 with bulk plus isochronous endpoints. FS, HS, and SS descriptor arrays are patched for endpoint addresses and endpoint companion parameters. `source_sink_complete()` is the shared completion handler that verifies OUT data, regenerates IN data, and resubmits requests. Configfs exposes attributes for pattern and all queue/packet/burst settings.

## Control Flow

`source_sink_alloc_inst()` creates an option object with defaults from `g_zero.h`. `source_sink_alloc_func()` snapshots options into a new function object and installs callbacks. The option stores reject writes while `refcnt` is nonzero, preventing live reconfiguration after a function has been allocated.

`sourcesink_bind()` allocates the interface ID, clamps burst and isochronous parameters, autoconfigures bulk endpoints, tries to autoconfigure isochronous endpoints, disables alt 1 descriptors if isochronous endpoints are unavailable, patches HS/SS descriptors, and assigns descriptor tables.

`sourcesink_set_alt()` disables any active endpoints and calls `enable_source_sink()`. Enable configures and enables bulk endpoints, queues `bulk_qlen` requests on each, and for alt 1 also enables/queues isochronous endpoints if present. `source_sink_start_ep()` sizes each request by endpoint type and speed, initializes IN buffers with zeros or mod63 data when requested, and queues the requests. `sourcesink_setup()` implements two vendor-specific control tests: request `0x5b` stores control OUT data in ep0's buffer and request `0x5c` returns it.

## Dependencies

The file depends on USB composite/gadget APIs, `linux/usb/func_utils.h` request helpers, and `g_zero.h` defaults plus loopback module init/exit integration. It assumes the UDC can support the chosen endpoints and that optional isochronous support may be absent without preventing bulk operation.

## Integration Points

The function registers as `SourceSink` and the module init also initializes the loopback function via `lb_modinit()`. It integrates with configfs through the `f_ss_opts` attributes, with USB composite through bind/set-alt/get-alt/setup/disable/free callbacks, and with compliance or stress-test hosts through continuous endpoint queueing and vendor-specific control transfers.

## Risks

The driver intentionally generates sustained USB traffic, so queue lengths and buffer sizes can consume substantial memory. Pattern `1` depends on host and gadget transfer sizing staying synchronized; short packets or controller behavior can expose expected desynchronization. Isochronous descriptor parameters are mostly trusted after range clamping, so invalid combinations may fail only when endpoints are enabled. `sourcesink_setup()` reuses the shared ep0 buffer for write/read tests, so intervening control requests can overwrite test data as noted in the source.

## Test/Build Signals

Build signals include successful compilation of source/sink and loopback registration. Runtime checks should verify configfs attributes, enumeration with alt 0 and optional alt 1 descriptors, bulk IN/OUT traffic at configured queue depth, pattern 0 and mod63 validation, pattern 2 no-check mode, vendor control write/read echo behavior, and graceful operation on UDCs without isochronous endpoints. Stress tests should vary `bulk_buflen`, queue lengths, maxburst, and speed.
