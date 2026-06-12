# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_proxy.c

## Purpose
This file implements the i915-mediated GSC proxy flow that relays messages between GSC firmware and CSME through the MEI GSC proxy component.

## Important APIs/Data Structures
Public functions are `intel_gsc_proxy_init()`, `intel_gsc_proxy_fini()`, `intel_gsc_proxy_request_handler()`, and `intel_gsc_proxy_irq_handler()`. Internal structures include firmware-defined `intel_gsc_proxy_header`, proxy message type enum, and `gsc_proxy_msg`. A 64 KiB shared channel is split into 32 KiB GSC and CSME directions.

## Control Flow
Initialization allocates a GuC-mapped channel and registers a typed component. Binding enables HECI2 IRQs and stores the MEI component pointer. Proxy handling waits for component bind, clears interrupt status, sends a query to GSC, validates GSC-to-CSME headers, relays payloads to MEI, validates CSME-to-GSC headers, and loops until GSC sends an END message. IRQ handling sets a work action and queues the GSC worker.

## Dependencies
It depends on Linux component framework, `i915_gsc_proxy_mei_interface`, HECI registers, GuC VMA allocation, GSC HECI command submission, runtime PM locking, and the GSC UC workqueue.

## Integration Points
`intel_gsc_uc.c` invokes proxy initialization/finalization and runs the request handler after firmware load or HECI2 interrupts. MEI binds through the component ops to provide `send` and `recv`.

## Risks
The proxy is asynchronous and component binding can lag firmware load, so timeout handling matters. Header source/destination/length validation protects both sides from malformed messages. Missing `CONFIG_INTEL_MEI_GSC_PROXY` prevents full proxy setup.

## Test/Build Signals
Build signal depends on MEI proxy component headers/config. Runtime signals include component bind/unbind logs, successful proxy init status in GSC firmware registers, and errors for invalid headers, MEI send/recv failure, or missing component.
