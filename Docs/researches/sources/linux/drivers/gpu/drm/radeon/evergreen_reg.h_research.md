# Research: sources/linux/drivers/gpu/drm/radeon/evergreen_reg.h

## Purpose

`evergreen_reg.h` defines Evergreen and Northern Islands display, audio, GPIO, DIG, DP, and related register offsets plus bitfield helpers. It is a hardware register map header used by Radeon display and audio code to build readable register programming sequences.

## Important APIs/Data Structures

This file does not define C functions or runtime structures. Its important API surface is preprocessor constants and bitfield macros:

- Indirect access and control registers such as `TN_SMC_IND_INDEX_0`, `EVERGREEN_PIF_PHY*_INDEX/DATA`, `EVERGREEN_MM_INDEX_HI`, and `EVERGREEN_CG_IND_ADDR/DATA`.
- Display graphics plane registers and field encoders under `EVERGREEN_GRPH_*`, including depth, format, tiling banks, bank width/height, tile split, macro tile aspect, array mode, endian swap, crossbar selection, surface addresses, pitch, offsets, and update controls.
- Cursor, LUT, viewport, vline, CRTC, and HPD GPIO register groups.
- CRTC register offsets for six display controllers.
- HDMI, DIG, and DP base/register offset definitions such as `EVERGREEN_HDMI_BASE`, `NI_DIG*_REGISTER_OFFSET`, `NI_DIG_FE_CNTL`, `NI_DIG_BE_CNTL`, and `EVERGREEN_DP_SEC_*`.
- UNIPHY register offsets and PLL enable bit definitions.

## Control Flow

There is no runtime control flow. The header is processed through an include guard and expands constants/macros wherever included. Field helper macros take raw values and shift/mask them into hardware register bit positions.

## Dependencies

The file has no includes of its own and assumes consumers provide any broader Radeon/DRM context. Its values must match the Evergreen/Northern Islands hardware programming model and companion headers that define additional register blocks, notably files such as `evergreend.h` in this subset's consumers.

## Integration Points

The definitions are used by display controller setup, cursor programming, plane surface programming, HPD handling, HDMI/DP audio packet programming, DIG frontend/backend setup, and UNIPHY/PLL code. In this work item, `evergreen_hdmi.c` uses the DP secondary stream register definitions and related bit macros to enable DP audio packets.

## Risks

Register header mistakes are high-impact because they compile cleanly but can write the wrong hardware address or bit. Offset groups for six CRTCs/DIGs/DP blocks depend on correct base arithmetic. Bitfield macros must preserve masks and shifts exactly, especially tiling and surface-address fields. Some macros use overlapping numeric encodings for different pixel depths, so callers must pair depth and format consistently.

## Test/Build Signals

Build signals include successful compilation of display and audio code that includes the header. Runtime signals include correct plane scanout, cursor updates, LUT programming, HPD behavior, HDMI/DP audio enablement, and no register-write warnings or display bring-up failures. Hardware-specific validation is required because macro errors usually surface as broken modesetting rather than compile failures.
