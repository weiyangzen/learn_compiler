# Research: sources/linux/drivers/staging/media/atomisp/pci/input_system_local.h

## Purpose
This header defines local input-system configuration structs and enums used to assemble receiver, controller, switch, backend, and channel configuration.

## Important APIs/Data Structures
It defines configuration IDs, `ctrl_unit_cfg_t`, `input_system_network_cfg_t`, channel and backend config types, `input_switch_cfg_channel_t`, `input_switch_cfg_t`, target unions, MIPI compression enums, RX mode/config types, and includes ISP2401/ISP2400 local extensions.

## Control Flow
No local implementation exists. Higher-level code populates these structs and passes them to platform-specific input-system configuration routines.

## Dependencies
It includes `type_support.h`, `input_system_global.h`, `isp2401_input_system_local.h`, and `isp2400_input_system_local.h`.

## Integration Points
`ia_css_stream` stores an `rx_cfg_t` built from stream input configuration. Input-system setup uses these local structs to configure CSI ports, virtual channels, compression, backend targets, and input switch routing.

## Risks
The structures combine generic and platform-specific fields, so partial initialization can leave invalid routing. Compression bit-depth constants must match CSI receiver expectations.

## Test/Build Signals
Build validates platform extension headers and typedefs. Runtime signals include correct MIPI RX setup, compression handling, and multi-channel routing.
