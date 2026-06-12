# Research: sources/linux/include/media/v4l2-mediabus.h

## Purpose
`v4l2-mediabus.h` defines kernel-side media bus configuration structures, flags, bus types, and small conversion helpers between media-bus frame formats and pixel formats. It describes physical and signaling properties for parallel, BT.656, CSI-1/CCP2, CSI-2 D-PHY, CSI-2 C-PHY, and DPI interfaces.

## Important APIs/Data Structures
Parallel flags describe master/slave mode, sync polarities, pixel clock sampling, data polarity, field polarity, sync-on-green, and data-enable polarity. Serial flags include CSI-2 non-continuous clock support and maximum data lanes. `enum v4l2_mbus_csi2_cphy_line_orders_type` defines C-PHY line orders.

Bus-specific structures are `struct v4l2_mbus_config_mipi_csi2`, `struct v4l2_mbus_config_parallel`, and `struct v4l2_mbus_config_mipi_csi1`. `enum v4l2_mbus_type` identifies the active interface. `struct v4l2_mbus_config` combines type, link frequency, and bus-specific union. Format helpers are `v4l2_fill_pix_format()`, `v4l2_fill_mbus_format()`, `v4l2_fill_pix_format_mplane()`, and `v4l2_fill_mbus_format_mplane()`.

## Control Flow
Subdevice pad operations report bus configuration using one bus type and the corresponding union member. Consumers copy or transform image geometry and colorimetry between media-bus and pixel-format structures through inline helpers. Firmware parsing in `v4l2-fwnode.h` also fills these bus configuration structures.

## Dependencies
The header includes userspace-visible `linux/v4l2-mediabus.h` and Linux bit operations.

## Integration Points
It integrates with subdevice pad operations, firmware-node endpoint parsing, sensor/receiver link validation, V4L2 pixel format negotiation, and media graph setup.

## Risks
The comments require one and only one bit from each flag group; conflicting polarity or mode flags are invalid but represented as raw bits. The header itself notes a TODO to replace flags with structured fields. Format-fill helpers copy common fields only; callers must set bytes-per-line, sizeimage, plane layout, or media-bus code details as appropriate.

## Test/Build Signals
Tests should validate that drivers report non-conflicting flags, correct lane counts and polarities, expected link frequencies, and accurate copy of width, height, field, colorspace, YCbCr encoding, quantization, and transfer function between media-bus and pixel format structures.
