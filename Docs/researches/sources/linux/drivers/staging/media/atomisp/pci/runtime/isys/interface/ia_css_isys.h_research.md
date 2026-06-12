# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/interface/ia_css_isys.h

## Purpose
This header declares the runtime input-system API for ISP2400/2401 initialization, CSI receiver configuration, stream-format conversion, virtual input-system stream creation, and ISYS resource managers.

## Important APIs/data structures
Important APIs include `ia_css_isys_init()`, `ia_css_isys_uninit()`, `ia_css_isys_port_to_mipi_port()`, CSI stream register/unregister, compressed-format conversion, alignment calculation, RX IRQ helpers, `ia_css_isys_stream_create()`, `ia_css_isys_stream_destroy()`, `ia_css_isys_stream_calculate_cfg()`, and resource-manager acquire/release calls for CSI RX LUT, ibuf, DMA channels, and stream2mmio SIDs. `ia_css_isys_descr_t` aliases `isp2401_input_system_cfg_t`.

## Control flow
Callers initialize ISYS, map or configure input ports, convert stream formats to MIPI format IDs, create virtual streams, calculate hardware config structures, and eventually destroy streams and uninitialize resources.

## Dependencies
The header depends on input-system, input-port, stream-format, stream-public, and system-global declarations plus `ia_css_isys_comm.h`.

## Integration points
`isys_init.c` implements init/uninit dispatch. `rx.c` implements receiver/format helpers. `virtual_isys.c` creates and configures streams. Resource managers under `runtime/isys/src` implement the acquire/release APIs.

## Risks
The API mixes boolean-style error values for stream creation with kernel-style `int` errors elsewhere. Resource-manager users must release every acquired resource along all failure paths.

## Test/build signals
Build coverage should catch input-system type drift. Runtime tests should initialize both ISP2400 and ISP2401 paths, map MIPI ports, convert formats/compression, configure RX, create/destroy streams with metadata, and exhaust/release each resource manager.
