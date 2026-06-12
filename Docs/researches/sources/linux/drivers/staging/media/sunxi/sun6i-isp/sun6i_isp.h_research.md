# Research: sources/linux/drivers/staging/media/sunxi/sun6i-isp/sun6i_isp.h

## Purpose
This header defines the shared Sun6i ISP device model, common buffer wrapper, table descriptors, variant data, and cross-component helper declarations.

## Important APIs/Data Structures
Key definitions include `SUN6I_ISP_NAME`, `SUN6I_ISP_DESCRIPTION`, `enum sun6i_isp_port`, `struct sun6i_isp_buffer`, `struct sun6i_isp_v4l2`, `struct sun6i_isp_table`, `struct sun6i_isp_tables`, `struct sun6i_isp_device`, and `struct sun6i_isp_variant`.

## Control Flow
The header itself has no runtime control flow. It defines the shared state that core, proc, capture, and params files mutate during probe, streaming, buffer queuing, and interrupt handling.

## Dependencies
It depends on V4L2 device and videobuf2 V4L2 types, plus local capture, params, and proc headers.

## Integration Points
Every Sun6i ISP implementation file includes this header. It ties subcomponent state into one `struct sun6i_isp_device` and exposes table/state helpers from `sun6i_isp.c`.

## Risks
Including component headers from this shared header creates tight coupling and potential include-order sensitivity. `sun6i_isp_address_value()` is declared here but not defined in the listed source set, so its implementation must exist outside this subset or be unused in the built objects.

## Test/Build Signals
Successful compilation of all Sun6i ISP objects validates structure visibility. Runtime validation is indirect through shared state updates across capture, params, and proc components.
