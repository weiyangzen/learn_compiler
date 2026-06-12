# Research: sources/linux/drivers/media/i2c/adv748x/adv748x-core.c

## Purpose
`adv748x-core.c` is the central driver for ADV748x HDMI/analog receivers. It manages register-page I2C clients and regmaps, parses device-tree endpoints, resets and initializes hardware, powers CSI-2 transmitters, handles media-link setup between internal subdevices, and probes/cleans up the HDMI, AFE, TXA, and TXB subdevices.

## Important APIs/data structures
`struct adv748x_state` from `adv748x.h` is the root object containing the main I2C client, mutex, endpoint nodes, per-page I2C clients/regmaps, and the `hdmi`, `afe`, `txa`, and `txb` sub-states. `adv748x_regmap_cnf[]` configures 8-bit no-cache regmaps for all pages. `adv748x_default_addresses[]` maps page names to default I2C addresses.

The file defines exported helpers `adv748x_read()`, `adv748x_write()`, `adv748x_write_block()`, `adv748x_tx_power()`, and `adv748x_subdev_init()`. Internal register tables `adv748x_init_hdmi[]` and `adv748x_init_afe[]` contain required HDMI/CP and AFE/SDP initialization writes.

## Control flow
Probe allocates state, initializes TXA/TXB metadata, parses endpoints and CSI-2 lane counts, configures the IO regmap, identifies the chip, creates ancillary clients for the remaining register pages, resets the device, initializes HDMI, AFE, TXA, and TXB subdevices, and unwinds each layer on error.

Reset performs a software reset, disables CEC wake from powerdown, enables I2C auto-increment, programs ancillary page addresses into IO registers, writes HDMI and AFE recommended initialization tables, selects the default AFE input, briefly powers TXA/TXB up and down to reset them, enables the receiver block, conditionally enables TX outputs, sets virtual channel 0, and configures CP freerun behavior.

Media link setup enforces only one active source per CSI-2 transmitter, updates `tx->src`, `state->afe.tx`, and `state->hdmi.tx`, adjusts active lanes for AFE over TXA, and rewrites IO register 0x10 to select CSI output routing.

## Dependencies
This file depends on Linux I2C, regmap, OF graph parsing, V4L2 fwnode endpoint parsing, media entity operations, V4L2 subdev/device APIs, mutexes, and the sibling ADV748x source files for HDMI, AFE, and CSI-2 init/cleanup functions.

## Integration points
OF compatibles are `"adi,adv7481"` and `"adi,adv7482"`. Device-tree endpoints define enabled input/output ports and CSI-2 lane counts. The core creates internal media links, registers TX subdevices asynchronously, and relies on the CSI-2 subdevice `registered` hook to register/link HDMI and AFE sources into the same V4L2 device.

## Risks
The driver depends heavily on magic ADI-required writes and exact power-up/down sequencing. Endpoint parsing requires at least one input and one output endpoint and rejects duplicate port endpoints. Ancillary I2C client setup can partially succeed; cleanup must track created clients correctly. `adv748x_subdev_init()` uses `adv748x_sd_to_csi2(sd)` inside `is_tx()` for all subdevs, relying on macro/container behavior that is subtle for non-TX subdevices.

## Test/build signals
Build with `CONFIG_VIDEO_ADV748X`. Runtime signals include chip revision logging, successful creation of all page regmaps, correct endpoint/lane parsing, media graph with HDMI/AFE/TXA/TXB as appropriate, link setup rejecting conflicting routes, resume reinitializing hardware, and valid streaming over TXA/TXB.
