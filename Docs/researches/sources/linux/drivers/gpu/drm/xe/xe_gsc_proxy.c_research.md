# Research: sources/linux/drivers/gpu/drm/xe/xe_gsc_proxy.c

## Purpose
`xe_gsc_proxy.c` implements the software proxy that relays messages between integrated GSC firmware and CSME through the MEI GSC proxy component. It is required because GSC cannot directly communicate with CSME on these platforms.

## Important APIs and Data Structures
The public functions are `xe_gsc_proxy_init`, `xe_gsc_proxy_start`, `xe_gsc_proxy_init_done`, `xe_gsc_wait_for_proxy_init_done`, `xe_gsc_proxy_request_handler`, and `xe_gsc_proxy_irq_handler`. The implementation uses `struct xe_gsc.proxy` fields: MEI component pointer, mutex, component/started flags, shared GGTT BO, GSC iosys maps, and CPU buffers for CSME traffic. Protocol data is described by `struct xe_gsc_proxy_header`, GSC HECI headers, and `GSC_PROXY_*` constants.

## Control Flow
Initialization validates MEI proxy support, rejects non-root tiles, allocates a 64 KiB channel split into 32 KiB GSC-to-host and host-to-GSC halves, registers a typed component, and installs a managed removal action. Starting the proxy enables HECI2 interrupts and manually triggers the first proxy request. A proxy request builds a GSC proxy query, submits it to GSC, validates the reply header, forwards GSC payload to CSME through the MEI component, validates CSME's reply, copies it back into the GSC input buffer, and repeats until GSC returns `PROXY_END`. Later HECI2 interrupts schedule `GSC_ACTION_SW_PROXY` on the GSC workqueue.

## Dependencies
This file depends on Linux component binding, Intel MEI/i915 GSC proxy interfaces, Xe BO/GGTT allocation, forcewake, runtime PM, MMIO HECI registers, GSC submit helpers, map helpers, GT logging, and tile root checks.

## Integration Points
`xe_gsc.c` calls proxy init during firmware setup and proxy start after firmware upload. Interrupt handling calls `xe_gsc_proxy_irq_handler`. Component bind/unbind connects Xe to the MEI device and flushes GSC work before dropping the component pointer.

## Risks
The proxy is asynchronous relative to component binding, so request handling polls up to 20 seconds for the MEI component. Header validation must reject malformed direction, payload length, invalid type, and status values or stale/stomped messages could be forwarded. Interrupt toggling must avoid setting the HECI reset bit. Buffer sizes are fixed at the protocol maximum; incorrect length accounting can overflow the channel or truncate messages. Removal deliberately combines stop and component removal because proxy start may race module unload.

## Test and Build Signals
Build depends on `CONFIG_INTEL_MEI_GSC_PROXY` for a functional proxy; without it init returns `-ENODEV` and GSC init tolerates that path. Runtime signals include proxy init reaching `HECI1_FWSTS1_PROXY_STATE_NORMAL`, successful component bind/unbind, no "invalid proxy header" logs, and interrupt-driven proxy requests completing without disabling the proxy.
