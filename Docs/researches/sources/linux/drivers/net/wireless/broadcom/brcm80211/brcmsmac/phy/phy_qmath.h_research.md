# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy/phy_qmath.h

## Purpose
This header declares the Broadcom PHY fixed-point math helpers implemented in `phy_qmath.c`.

## Important APIs/Data Structures
- Declares unsigned and signed 16-bit multiply helpers: `qm_mulu16()` and `qm_muls16()`.
- Declares saturated add/subtract helpers: `qm_add32()`, `qm_add16()`, and `qm_sub16()`.
- Declares bounded shift helpers: `qm_shl32()`, `qm_shl16()`, and `qm_shr16()`.
- Declares `qm_norm32()` for redundant-sign-bit counting.
- Declares `qm_log10()` with pointer outputs for the fixed-point logarithm and its Q-format.

## Control Flow
The header has no runtime control flow. It provides an include guard and function prototypes for callers that need fixed-point arithmetic.

## Dependencies
- Includes `<types.h>` for `u16`, `s16`, and `s32`.
- The declarations are satisfied by `phy_qmath.c`.

## Integration Points
- Included by `phy_qmath.c` for implementation/prototype consistency.
- Included by LCN PHY logic that needs logarithmic and saturated fixed-point calculations.

## Risks
- The API exposes raw pointer outputs in `qm_log10()`; callers must pass valid `s16 *` storage.
- No precondition documentation is enforced at compile time, especially around `qm_log10()` input sign/range and Q-format.
- Any prototype change must remain synchronized with `phy_qmath.c` and all PHY call sites.

## Test/Build Signals
- Compile-time checking catches signature mismatches between callers and the implementation.
- Because this is a small declaration-only header, behavioral validation depends on tests or runtime paths that exercise `phy_qmath.c`.
