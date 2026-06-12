# Research: sources/linux/drivers/gpu/drm/hisilicon/hibmc/dp/dp_aux.c

## Purpose

This file implements the Hibmc DisplayPort AUX channel. It initializes DRM DP AUX support, builds hardware AUX commands from `drm_dp_aux_msg`, writes and reads AUX data registers, starts transfers, polls for completion, parses hardware status, resets the AUX block on timeout, and returns byte counts or errno values to DRM DP helper users.

## Important APIs/Data Structures

- `hibmc_dp_aux_init()` is the external initializer that configures AUX timing fields and registers the `drm_dp_aux` transfer callback.
- `hibmc_dp_aux_xfer()` is the `drm_dp_aux.transfer` implementation.
- `hibmc_dp_aux_build_cmd()` encodes request type, request length or I2C address-only flag, and AUX address into the hardware command register format.
- `hibmc_dp_aux_parse_xfer()` decodes `HIBMC_DP_AUX_STATUS`, sets `msg->reply`, handles timeout, validates ACK/data byte counts, reads returned data, and maps protocol cases to return values.
- `hibmc_dp_aux_read_data()` and `hibmc_dp_aux_write_data()` pack and unpack byte buffers into 32-bit AUX data registers.

## Control Flow

- Initialization programs sync length, timeout, and minimum pulse fields in `HIBMC_DP_AUX_REQ`, assigns callback metadata (`transfer`, `name`, `drm_dev`), calls `drm_dp_aux_init()`, and stores the AUX pointer in `dp_dev`.
- Each transfer clears write data registers, writes outgoing message bytes, builds and writes the command/address register, sets the AUX request bit, and polls until hardware clears that request bit.
- If polling times out, the AUX reset bit is toggled and the error is returned.
- On completion, status parsing checks hardware timeout, handles address-only messages, requires native ACK for data transfers, validates successful write/read byte counts, copies read bytes into `msg->buffer`, and returns the transferred size.

## Dependencies

The file depends on Linux MMIO, bitfield, min/max, and `readl_poll_timeout()` helpers; DRM device/print and DP AUX helper APIs; and Hibmc DP internal headers `dp_comm.h`, `dp_reg.h`, and `dp_hw.h`. Register field writes use `hibmc_dp_reg_write_field()` from `dp_comm.h`.

## Integration Points

- DP link training, DPCD reads, EDID-over-AUX, and downstream-port discovery use the `drm_dp_aux` object initialized here.
- `struct hibmc_dp` owns the public `drm_dp_aux`, while `struct hibmc_dp_dev` owns MMIO base and stores the AUX pointer.
- Hardware register definitions from `dp_reg.h` and `dp_hw.h` define the fields manipulated here.

## Risks

- AUX byte packing assumes little-endian register byte order; changes to hardware layout or porting assumptions would corrupt AUX payloads.
- `hibmc_dp_aux_parse_xfer()` only accepts selected request forms (`DP_AUX_*` with `MOT` for I2C), so unsupported request variants return `-EINVAL`.
- Partial read byte counts return `-EBUSY`, which may trigger retries at higher layers; wrong byte-count interpretation could cause failed EDID or DPCD reads.
- Timeout recovery resets only the AUX block. Repeated timeouts may indicate deeper link, clock, or PHY issues outside this file.
- The command builder uses `msg->size - 1` in a bitfield; callers must respect DP AUX maximum message sizes.

## Test/Build Signals

- Build signal: the file compiles with current DRM DP helper APIs and Hibmc register field names.
- Runtime signal: DPCD reads, link training AUX transactions, and EDID-over-AUX complete with ACK replies and expected byte counts.
- Failure signal: `-ETIMEDOUT`, `-EIO`, `-EBUSY`, or `-EINVAL` returns from AUX transfers indicate hardware timeout, non-ACK reply, partial data, or unsupported request encoding.
