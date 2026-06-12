# Research: sources/linux/drivers/gpu/drm/bridge/imx/imx-ldb-helper.h

## Purpose

This header defines shared data structures, control-bit macros, and helper prototypes for i.MX LVDS Display Bridge drivers.

## Important APIs/Data Structures

- `LDB_CH*_MODE_EN`, `LDB_SPLIT_MODE_EN`, data-width, bit-mapping, and VSYNC polarity macros describe common LDB control register fields.
- `MAX_LDB_CHAN_NUM` fixes the helper model at two LVDS channels.
- `enum ldb_channel_link_type` distinguishes single-link, dual-link even/odd, and dual-link odd/even modes.
- `struct ldb_channel` embeds a DRM bridge and stores downstream bridge, OF node, channel index, availability, negotiated bus formats, and link type.
- `struct ldb` stores the syscon regmap, device, channel pointers, control register offset, shadow control value, and available channel count.
- Prototypes expose classification, atomic, attach, initialization, bridge discovery, add, and remove helpers.

## Control Flow

- Platform LDB drivers include this header, allocate their own wrapper structs around `struct ldb_channel`, and pass them to the helper functions.
- Bridge callbacks can recover channel state with `bridge_to_ldb_ch()`.
- Helper functions use `struct ldb` and `struct ldb_channel` to maintain common bridge-chain and register state.

## Dependencies

- Linux device, kernel, OF, and regmap headers.
- DRM atomic, bridge, device, encoder, and modeset helper headers.
- The implementation in `imx-ldb-helper.c`.

## Integration Points

- `imx8qm-ldb.c` uses the header to compose its platform-specific LDB driver.
- Other i.MX LDB drivers can reuse the same two-channel model and exported helpers.
- The control-bit definitions form the common register contract with platform-specific additions.

## Risks

- The fixed two-channel array does not model future hardware with more channels.
- The shadow `ldb_ctrl` must be managed consistently by platform code and helpers to avoid stale bits across modesets.
- Bus format fields are stored as plain `u32` values and depend on atomic check being called before mode set.

## Test/Build Signals

- Any driver selecting `DRM_IMX_LDB_HELPER` should compile with this header.
- Runtime bridge callbacks should verify `bridge->driver_private` is set to a valid `struct ldb_channel` before helper calls.
- Dual-link configurations should verify link type fields and control-bit output.
