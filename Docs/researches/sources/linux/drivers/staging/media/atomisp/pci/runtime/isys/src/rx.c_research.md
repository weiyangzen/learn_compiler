# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/src/rx.c

## Purpose
This file implements CSI receiver interrupt control, MIPI format mapping, compression conversion, input-system alignment selection, lane configuration, and RX hardware setup/disable.

## Important APIs/data structures
Public APIs include `ia_css_isys_rx_enable_all_interrupts()`, `ia_css_isys_port_to_mipi_port()`, IRQ get/clear/translate helpers, `ia_css_isys_convert_stream_format_to_mipi_format()`, `ia_css_isys_convert_compressed_format()`, `ia_css_csi2_calculate_input_system_alignment()`, `ia_css_isys_rx_configure()`, and `ia_css_isys_rx_disable()`. Static helpers map format enums for ISP2400 and ISP2401 and map compression type to MIPI predictor.

## Control flow
IRQ enable reads a port register, ORs receiver error bits, writes it back, and enables the nested CSS receiver IRQ. Format conversion first handles compressed RAW custom types, then dispatches to ISP2400 or ISP2401 mapping. RX configure validates mode/port, disables the port, writes timing/count registers and GPREG routing based on buffered-sensor mode, configures global two-ppc only if no ports are already enabled, enables the port, and selects the CSI backend.

## Dependencies
It uses inline input-system register access, receiver register helpers, IRQ APIs, CSS stream/input enums, MIPI constants, and ISP vector/DDR constants.

## Integration points
Input FIFO uses the format conversion helper. Stream setup uses alignment and compression conversion. Sensor start paths call RX configure and IRQ management before data capture.

## Risks
RX clear writes a remapped mask to the IRQ enable register, which the source comments question. Global two-ppc settings are shared across ports. Format mappings reject several 16-bit YUV formats, and compressed format handling has duplicated cases/comments that deserve build and runtime attention.

## Test/build signals
Tests should verify every supported input format maps correctly on ISP2400 and ISP2401, unsupported formats return `-EINVAL`, IRQ bit translation is complete, compression schemes set the expected fields, and RX configure writes expected registers for buffered and non-buffered modes.
