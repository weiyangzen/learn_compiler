# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_ddc_types.h

## Purpose

`dc_ddc_types.h` defines the data contracts for DDC, I2C, and DisplayPort AUX transactions in Display Core. It describes raw AUX request/reply payloads, higher-level AUX and I2C payload formats, DDC pin/service state, EDID buffering, transaction modes, dongle classification, and a small set of DDC workarounds/flags.

## Important APIs/Data Structures

- `enum aux_transaction_type` distinguishes native DP AUX from I2C-over-AUX.
- `enum i2caux_transaction_action` encodes AUX/I2C read, write, status, MOT, and DP native operations.
- `struct aux_request_transaction_data` carries transaction type, action, 20-bit address, defer delay, length, and data pointer.
- `enum aux_transaction_reply` describes AUX ACK/NACK/DEFER, I2C-over-AUX ACK/NACK/DEFER, HPD disconnect, and invalid status.
- `struct aux_reply_transaction_data` carries reply status, length, and data pointer.
- `struct aux_payload` is the common public payload for AUX transfers, with I2C-over-AUX, write, MOT, status-update, address, length, data, optional reply byte, and defer-delay fields.
- `struct i2c_payload` and `struct i2c_command` describe one or more I2C operations, command engine selection, and bus speed.
- `struct ddc` binds GPIO data/clock pins, hardware DDC info, and DC context.
- `struct ddc_service` keeps the active DDC pin, flags, workaround bits, transaction type, dongle type, DC context/link, current address, and EDID buffer.

## Control Flow

This header contains no executable functions. It defines the state and payloads that DDC/AUX implementation code consumes. Typical flow is: callers build an `aux_payload` or `i2c_command`; DDC/AUX service code maps that into `aux_request_transaction_data` or low-level I2C operations; the implementation fills reply status/data and stores EDID data in `ddc_service::edid_buf` as discovery progresses.

## Dependencies

- Uses standard integer and boolean types from the DC/kernel include environment.
- References `struct gpio`, `struct dc_context`, and `struct dc_link` by pointer.
- Constants `DEFAULT_AUX_MAX_DATA_SIZE`, `DC_MAX_EDID_BUFFER_SIZE`, and `DC_EDID_BLOCK_SIZE` set common payload and EDID sizes.

## Integration Points

`dc.h` declares public I2C and AUX APIs that consume `struct i2c_command`, `struct aux_payload`, and `struct ddc_service`. Link detection, EDID reading, DPCD access, MST branch handling, dongle detection, HDCP sideband transactions, and panel control paths all depend on these types to share DDC/AUX state without exposing a concrete bus implementation.

`struct ddc_service` also ties DDC state to a `dc_link`, which lets detection and link-management code preserve EDID, transaction mode, internal-display flags, and dongle type between operations.

## Risks

- `aux_payload::length` and `i2c_payload::length` are caller-supplied and must be bounded by implementation code; the header only defines the default AUX maximum.
- `DC_MAX_EDID_BUFFER_SIZE` is fixed at 2048 bytes, so EDID reads must avoid overflow and handle truncated or malformed EDID data.
- Reply constants intentionally overlap between AUX and I2C status fields; consumers must interpret them in the correct transaction context.
- `DDC_I2C_COMMAND_ENGINE` defaults to software I2C, so hardware-engine assumptions in callers would be wrong unless explicitly selected.
- Bitfield layout in `union ddc_wa` and `struct ddc_flags` is compact but should not be treated as a stable external ABI.

## Test/Build Signals

Build coverage should compile DDC service, link detection, AUX transfer, and public `dc.h` users against these definitions. Tests should exercise native AUX, I2C-over-AUX with MOT, DEFER/NACK handling, HPD disconnect replies, multi-payload I2C commands, software versus hardware engine selection, EDID block accumulation up to the fixed buffer size, and dongle classification state.
