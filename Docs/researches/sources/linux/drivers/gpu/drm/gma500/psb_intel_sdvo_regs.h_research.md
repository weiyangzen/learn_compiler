# Research: sources/linux/drivers/gpu/drm/gma500/psb_intel_sdvo_regs.h

## Purpose

This header defines the SDVO protocol used by the gma500 SDVO driver. It contains output flag bits, packed command argument/response layouts, I2C register addresses, command opcodes, status codes, TV/HDTV/LVDS/enhancement structures, power-state constants, and HDMI-related command definitions.

## Important APIs/Data Structures

- Output flags such as `SDVO_OUTPUT_TMDS0`, `SDVO_OUTPUT_RGB0`, `SDVO_OUTPUT_CVBS0`, `SDVO_OUTPUT_SVID0`, and `SDVO_OUTPUT_LVDS0/1` describe what function blocks an SDVO device exposes.
- `struct psb_intel_sdvo_caps` is the 8-byte capability response with vendor/device IDs, SDVO version, input mask, scaling support, stall support, and output flags.
- `struct psb_intel_sdvo_dtd` mirrors an EDID detailed timing descriptor split into two SDVO command payloads.
- Pixel clock, preferred timing, trained input, in/out map, interrupt source, TV format, panel power sequencing, enhancements, and encode structs define packed wire formats.
- `SDVO_I2C_ARG_*`, `SDVO_I2C_OPCODE`, `SDVO_I2C_CMD_STATUS`, and `SDVO_I2C_RETURN_*` define the SDVO I2C register file accessed by `psb_intel_sdvo.c`.
- `SDVO_CMD_*` constants enumerate reset, capabilities, timings, power, TV, LVDS, enhancement, DDC bus switch, and HDMI/audio infoframe commands.

## Control Flow

There is no executable control flow. The implementation writes argument bytes to `SDVO_I2C_ARG_*`, writes an opcode from this header, polls `SDVO_I2C_CMD_STATUS`, and reads return bytes into the packed structures defined here. Command grouping dictates the driver sequence: select target input/output, set timings, set power or active outputs, and query properties.

## Dependencies

The header depends on fixed-width kernel types such as `u8`, `u16`, and `u32` provided by including files. Structure layout depends on packed attributes and bitfields matching the SDVO device protocol. It is consumed directly by `psb_intel_sdvo.c`.

## Integration Points

- SDVO command helpers use the opcode and register constants to construct I2C transfers.
- Mode conversion code fills `struct psb_intel_sdvo_dtd` for timing commands.
- Connector creation uses output flags to choose DRM connector and encoder types.
- TV/LVDS property code maps DRM properties to enhancement opcodes and packed reply formats.
- HDMI detection and audio/color handling use encode, colorimetry, audio, and HBUF command constants even though full HDMI infoframe programming is not implemented in this file set.

## Risks

- Packed bitfield layout is compiler-sensitive and protocol-sensitive. Any structure size change breaks SDVO command payloads.
- Several command comments refer to historical Intel names, so maintainers must map them carefully to the `psb_intel_*` structs used here.
- The command list is broad, but not every command is implemented or fully supported by the driver; unused constants can imply capabilities that are not actually available.
- Endianness and bitfield ordering matter because these structures are exchanged directly over I2C.

## Test/Build Signals

- Build signal: `BUILD_BUG_ON()` checks in the SDVO implementation validate important response and argument sizes.
- Runtime signal: successful `GET_DEVICE_CAPS`, timing, power-state, TV format, and enhancement commands indicate that these opcodes and structures match hardware expectations.
- Failure signal: `SDVO_CMD_STATUS_INVALID_ARG`, `NOTSUPP`, or short I2C responses often point to mismatched payload sizes or unsupported command use.
