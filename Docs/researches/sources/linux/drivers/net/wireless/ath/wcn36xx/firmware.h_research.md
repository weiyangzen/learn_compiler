# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/firmware.h

## Purpose

`firmware.h` defines the firmware feature capability enum and declares helper functions for operating on the capability bitmap. It is the shared interface between firmware capability exchange/parsing and driver code that gates behavior on supported firmware features.

## Important APIs/Data Structures

- `enum wcn36xx_firmware_feat_caps` assigns stable bit positions for firmware features such as `MCC`, `P2P`, `DOT11AC`, scan/roam/beacon offloads, power-save features, TDLS, WOW, extended scan, firmware stats, memory dump support, packet stats, Wi-Fi config, and antenna diversity selection.
- `MAX_FEATURE_SUPPORTED = 128` documents the maximum capability bitmap size.
- `wcn36xx_firmware_set_feat_caps()` sets a feature bit in a `u32` bitmap.
- `wcn36xx_firmware_get_feat_caps()` tests a feature bit and returns a boolean-like integer or negative error.
- `wcn36xx_firmware_clear_feat_caps()` clears a feature bit.
- `wcn36xx_firmware_get_cap_name()` returns a readable name for logging/debug output.

## Control Flow

This header has no executable flow. Its enum values drive bitmap control flow in `firmware.c` and feature-gated decisions in the rest of the driver. Callers pass a `u32 *bitmap` and one enum value into the declared helpers.

## Dependencies

- Requires Linux fixed-width type `u32` to be visible before inclusion. In this driver that is normally supplied through nearby kernel headers or `wcn36xx.h`.
- The helper definitions live in `firmware.c`.
- The enum values are tied to firmware/SMD message formats and must match the firmware's bit numbering.

## Integration Points

- `main.c` includes this header for feature capability logging and scan offload gating.
- SMD feature-capability exchange code uses the enum and helpers to populate `wcn->fw_feat_caps`.
- Debug and diagnostics integrate through `wcn36xx_firmware_get_cap_name()`.

## Risks

- Enum holes, such as the gap at value 50 and 59, are intentional ABI positions. Filling or renumbering them without firmware agreement would break capability interpretation.
- The declared bitmap API accepts only a raw pointer, so array length is a caller-side responsibility.
- `MAX_FEATURE_SUPPORTED` is 128 while the named feature list is shorter; code that iterates all 128 bits must tolerate unknown or unnamed capabilities.
- Adding a new enum value also requires updating the name table in `firmware.c` if readable logs are expected.

## Test/Build Signals

- Build signals: all users include the header cleanly and match the declared function signatures.
- Runtime signals: feature capability exchange produces correct bits in `wcn->fw_feat_caps`, and feature-gated behavior such as scan offload and VHT support decisions follows firmware capabilities.
- Review signal: new firmware capability additions should preserve numeric positions and add corresponding string-table entries.
