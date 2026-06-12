# Research: sources/linux/drivers/net/wireless/ath/wcn36xx/firmware.c

## Purpose

`firmware.c` implements small helpers for the WCN36xx firmware feature capability bitmap. It maps known capability enum values to printable names and provides set, get, and clear operations on the 128-bit bitmap exchanged with firmware.

## Important APIs/Data Structures

- `wcn36xx_firmware_caps_names[]` is an indexed string table keyed by `enum wcn36xx_firmware_feat_caps`. The `DEFINE()` macro makes each known capability print as its enum token.
- `wcn36xx_firmware_get_cap_name(enum wcn36xx_firmware_feat_caps x)` returns the printable capability name or `"UNKNOWN"` when the enum value is outside the table.
- `wcn36xx_firmware_set_feat_caps(u32 *bitmap, enum wcn36xx_firmware_feat_caps cap)` sets the bit for a capability.
- `wcn36xx_firmware_get_feat_caps(u32 *bitmap, enum wcn36xx_firmware_feat_caps cap)` returns `1` if the capability bit is set, `0` if clear, or `-EINVAL` for an invalid capability index.
- `wcn36xx_firmware_clear_feat_caps(u32 *bitmap, enum wcn36xx_firmware_feat_caps cap)` clears the bit for a capability.
- The bitmap is treated as four 32-bit words because valid capability values are `0..127`.

## Control Flow

Each bitmap helper validates that `cap` is in the 0 to 127 range. On invalid input, it logs a warning via `wcn36xx_warn()` and either returns or reports `-EINVAL`. Valid inputs compute `arr_idx = cap / 32` and `bit_idx = cap % 32`, then mutate or test `bitmap[arr_idx]` with a shifted bit mask. Name lookup checks the string-table array size and otherwise returns the indexed entry.

## Dependencies

- Includes `wcn36xx.h` for logging helpers, kernel error codes, integer types, and `ARRAY_SIZE()`.
- Includes `firmware.h` for `enum wcn36xx_firmware_feat_caps` and exported function declarations.
- Relies on callers to provide a bitmap with at least four `u32` elements for the full 128-bit range.

## Integration Points

- `main.c` uses `wcn36xx_firmware_get_feat_caps()` to decide whether scan offload is available and to print feature capabilities after firmware feature-cap exchange.
- SMD feature-capability exchange code fills or consumes the same bitmap using this helper API.
- Debug output uses `wcn36xx_firmware_get_cap_name()` to translate numeric firmware bits into readable capability names.

## Risks

- The set/get/clear helpers use `1 << bit_idx` with `1` as a signed int. For `bit_idx == 31`, this relies on compiler behavior that is common in kernel builds but is less explicit than `BIT(bit_idx)` or `1U << bit_idx`.
- The name table only has entries for the explicitly listed capabilities. Valid but unnamed capability indexes below 128 and holes in the enum can yield null table entries rather than `"UNKNOWN"` because the bounds check only covers array length.
- Callers must not pass a short bitmap; the helpers do not know the backing array length.
- Capability values are firmware ABI. Reordering enum values in `firmware.h` would change the meaning of existing bitmap bits.

## Test/Build Signals

- Build signals: no enum/table initializer mismatches and successful linkage for users in `main.c` and SMD code.
- Unit-level signals, if isolated tests are added: setting, getting, and clearing capabilities across word boundaries, including indexes 0, 31, 32, 62, and 127.
- Runtime signals: feature-cap exchange logs expected capability names and feature-gated paths such as scan offload are enabled only when their firmware bit is present.
