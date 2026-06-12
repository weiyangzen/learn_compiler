# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sdvo_regs.h

## Purpose

`intel_sdvo_regs.h` defines the SDVO command protocol: output bit masks, packed request/response structures, I2C register offsets, command opcodes, status codes, timing layouts, TV/LVDS/HDMI commands, and property/enhancement structures. It is the protocol contract consumed by `intel_sdvo.c`.

## Important APIs/data structures

- Output masks include `SDVO_OUTPUT_TMDS*`, `SDVO_OUTPUT_RGB*`, `SDVO_OUTPUT_CVBS*`, `SDVO_OUTPUT_SVID*`, `SDVO_OUTPUT_YPRPB*`, `SDVO_OUTPUT_SCART*`, and `SDVO_OUTPUT_LVDS*`.
- `struct intel_sdvo_caps` is the packed 8-byte response for `SDVO_CMD_GET_DEVICE_CAPS`.
- `struct intel_sdvo_dtd` mirrors an EDID-style detailed timing split into SDVO part 1 and part 2 command payloads.
- `struct intel_sdvo_pixel_clock_range`, `struct intel_sdvo_preferred_input_timing_args`, `struct intel_sdvo_in_out_map`, and `struct intel_sdvo_get_trained_inputs_response` model core command payloads.
- TV support is represented by `struct intel_sdvo_tv_format`, SDTV/HDTV resolution request/reply structures, and many TV enhancement command IDs.
- HDMI support is represented by encode/colorimetry/audio/hardware-buffer opcodes and `struct intel_sdvo_encode`.

## Control flow

The header itself has no executable control flow. Its definitions drive the command flow in `intel_sdvo.c`: arguments are written to `SDVO_I2C_ARG_*`, an opcode is written to `SDVO_I2C_OPCODE`, status is polled from `SDVO_I2C_CMD_STATUS`, and results are read from `SDVO_I2C_RETURN_*`. Commands that depend on current target input/output rely on prior `SDVO_CMD_SET_TARGET_INPUT` or `SDVO_CMD_SET_TARGET_OUTPUT` calls.

## Dependencies

The header depends on Linux compiler/type definitions for `__packed`, `u8`, and `u16`. It intentionally does not depend on DRM or i915 display structures.

## Integration points

- `intel_sdvo.c` uses this file for every SDVO command transaction and for all packed protocol structures.
- The DTD definitions integrate with DRM display modes via conversion helpers in the implementation.
- TV, LVDS, HDMI, and audio command groups integrate with DRM connector properties, panel handling, infoframes, and ELD/audio state.
- The I2C register offsets are the low-level bridge between the driver command helpers and the SDVO device firmware.

## Risks

- Packed bitfields and protocol structure sizes are ABI-sensitive; compiler layout assumptions must remain valid.
- Many comments document command preconditions, especially target input/output selection; violating those preconditions can program the wrong output.
- Typographical legacy comments do not affect build behavior but can make protocol interpretation harder.
- HDMI and TV command groups are optional device capabilities; users must query support before assuming commands work.
- DTD flag definitions partly mirror EDID flags, so changes must preserve compatibility with mode conversion code.

## Test/build signals

Compile-time checks in users, such as `BUILD_BUG_ON(sizeof(struct intel_sdvo_caps) != 8)`, are the primary structural signals. Runtime signals include successful SDVO capability reads, timing read/write commands, hotplug support queries, TV format/resolution queries, and HDMI infoframe/audio command success statuses.
