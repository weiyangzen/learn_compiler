# Research: sources/linux/drivers/media/i2c/adv748x/adv748x.h

## Purpose
`adv748x.h` is the shared private interface for the ADV748x split driver. It defines the register-page model, device-tree port numbers, media pad layouts, per-subdevice state structures, root driver state, register macros, and cross-file function declarations.

## Important APIs/data structures
The key enums are `adv748x_page`, `adv748x_ports`, `adv748x_csi2_pads`, `adv748x_hdmi_pads`, and `adv748x_afe_pads`. `struct adv748x_state` owns global device state, endpoint nodes, page clients/regmaps, and the HDMI/AFE/TXA/TXB sub-states. `struct adv748x_csi2`, `struct adv748x_hdmi`, and `struct adv748x_afe` define the private state for each subdevice.

The header declares register helpers (`adv748x_read`, `adv748x_write`, `adv748x_write_block`), page-specific macros (`io_read`, `hdmi_write`, `sdp_clrset`, `tx_write`, and others), media helper `adv748x_get_remote_sd()`, common subdev initializer `adv748x_subdev_init()`, TX power/pixel-rate helpers, and init/cleanup entry points for AFE, CSI-2, and HDMI.

## Control flow
There is no standalone runtime flow, but the header encodes control relationships: endpoint presence determines enabled AFE/HDMI/TX paths, TXA/TXB macros determine routing behavior, and page macros route register accesses to the correct regmap. Inline `adv748x_get_remote_sd()` resolves a connected media pad to its remote V4L2 subdev.

## Dependencies
The header includes Linux I2C types and assumes V4L2, media, regmap, and device-node types are available in including source files. It is shared by `adv748x-core.c`, `adv748x-afe.c`, `adv748x-csi2.c`, and `adv748x-hdmi.c`.

## Integration points
Every ADV748x implementation file includes this header. It is also the internal contract for cross-file symbols, so changes affect the full combined `adv748x.o` built by the directory Makefile. Device-tree bindings map directly to the port enum values.

## Risks
Macros such as `is_tx_enabled()`, `is_txa()`, and container conversions are compact but can be misused if new subdev types are added. Register definitions are centralized here, so incorrect bit masks affect multiple files. Endpoint-port enum values must stay aligned with device-tree binding expectations.

## Test/build signals
Compile all four ADV748x objects together. Runtime validation should exercise both HDMI and AFE paths, TXA/TXB endpoint combinations, register-page access macros, and media graph remote-pad resolution.
