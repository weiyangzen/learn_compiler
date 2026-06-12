# Research: sources/linux/drivers/gpu/drm/bridge/ite-it6263.c

## Purpose

This file implements the ITE IT6263 LVDS-to-HDMI DRM bridge. It configures the chip's LVDS receiver and HDMI transmitter register banks over I2C/regmap, handles single-link or dual-link LVDS input wiring, exposes HDMI detect/EDID/infoframe bridge operations, and chains to a downstream HDMI connector or bridge.

## Important APIs/Data Structures

- `struct it6263` stores the device, HDMI and LVDS I2C clients, two regmaps, DRM bridge, downstream bridge, LVDS data mapping, dual-link flag, and link swap flag.
- Separate regmap configs model the HDMI banked register space and the LVDS register space, including writeable/readable/volatile register filters.
- `it6263_bridge_funcs` supplies attach, mode validation, atomic enable/disable, detect, EDID read, input bus-format negotiation, HDMI TMDS validation, and HDMI/AVI infoframe hooks.
- `it6263_parse_dt()` reads LVDS `data-mapping`, gets the next bridge from port 2, and derives single-link or dual-link LVDS topology from ports 0 and 1.
- `it6263_read_edid()` implements block reads through the HDMI DDC FIFO registers.

## Control Flow

- Probe allocates a managed bridge, creates the HDMI regmap on the primary I2C client, gets optional reset GPIO, enables all required supplies, parses DT, performs hardware reset, programs the HDMI-side LVDS control I2C address, creates a dummy LVDS I2C device, creates the LVDS regmap, configures LVDS and HDMI defaults, and registers the DRM bridge.
- LVDS configuration resets the receiver, sets 8-bit color depth, selects VESA/SPWG or JEIDA mapping, chooses single-input/single-output or dual-input/single-output mode, configures AFE registers, and applies link swap for even/odd dual-link order.
- Atomic enable selects HDMI mode, updates DRM HDMI infoframes, configures HDMI AFE drive based on pixel clock above or below 80 MHz, resets video, waits up to three attempts for stable input video while reconfiguring LVDS between attempts, powers up HDMI AFE drive, clears AVMUTE, and enables repeated packets.
- Atomic disable asserts AVMUTE, disables packet generation, and powers down/resets the HDMI AFE driver.
- EDID reads use host DDC mode, segment/block offsets, 32-byte FIFO chunks, `regmap_read_poll_timeout()` for FIFO clear and read completion, and error checks for DDC no-ack, wait-bus, and arbitration loss.

## Dependencies

- Uses Linux I2C, regmap, regulator bulk enable, GPIO consumer, OF graph, delay helpers, and HDMI/media bus definitions.
- Uses DRM bridge, bridge connector, connector, EDID, OF LVDS, HDMI state/helper APIs, and atomic helpers.
- Requires DT graph ports for LVDS input and downstream bridge discovery.

## Integration Points

- Input LVDS mapping is taken from the sink-side `data-mapping` property through DRM OF LVDS helpers.
- Port 0 is the supported single-link LVDS input; ports 0 and 1 together indicate dual-link input; port 1 alone is rejected.
- Port 2 endpoint 0 supplies `next_bridge`, and `attach` can either create a bridge connector or honor `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- The bridge exposes HDMI-A metadata with vendor `ITE`, product `IT6263`, and bridge ops for detect, EDID, and HDMI packet handling.

## Risks

- HPD interrupt support is absent, so hotplug detection is polling/read based through `HDMI_REG_SYS_STATUS`.
- Only RGB888 LVDS JEIDA/SPWG input formats are accepted, and mode validation caps LVDS input clock at 150 MHz and HDMI TMDS character rate at 225 MHz.
- EDID reads depend on DDC polling timeouts and 32-byte chunks; any DDC error aborts the read.
- Hardware bring-up uses several magic AFE/LVDS values from vendor guidance, so changes require hardware validation.
- Video stable wait can still fail after three LVDS reconfiguration attempts, leaving only a warning.

## Test/Build Signals

- Build signal is successful I2C driver registration for `ite,it6263` and compilation against DRM HDMI bridge hooks.
- Probe signal is regulator enablement, reset completion, dummy LVDS I2C device creation, both regmaps initializing, and bridge registration.
- Runtime tests should cover HPD detect, EDID block reads, AVI and HDMI infoframe writes, single-link SPWG/JEIDA, dual-link odd/even order, and high/low pixel-clock AFE paths.
- Mode validation should reject clocks above 150 MHz pixel clock or 225 MHz TMDS character rate.
