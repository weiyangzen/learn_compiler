# Research: sources/linux/drivers/gpu/drm/display/Kconfig

## Purpose

This Kconfig fragment defines the DRM display helper module and optional helper features for bridge connectors, DisplayPort AUX, DisplayPort tunneling, DSC, HDCP, HDMI audio, HDMI CEC, HDMI state, and related debug support.

## Important APIs/Data Structures

Key symbols include `DRM_DISPLAY_DP_AUX_BUS`, `DRM_DISPLAY_HELPER`, `DRM_BRIDGE_CONNECTOR`, `DRM_DISPLAY_DP_AUX_CEC`, `DRM_DISPLAY_DP_AUX_CHARDEV`, `DRM_DISPLAY_DP_HELPER`, `DRM_DISPLAY_DP_TUNNEL`, `DRM_DISPLAY_DP_TUNNEL_STATE_DEBUG`, `DRM_DISPLAY_DSC_HELPER`, `DRM_DISPLAY_HDCP_HELPER`, `DRM_DISPLAY_HDMI_AUDIO_HELPER`, `DRM_DISPLAY_HDMI_CEC_HELPER`, `DRM_DISPLAY_HDMI_CEC_NOTIFIER_HELPER`, `DRM_DISPLAY_HDMI_HELPER`, and `DRM_DISPLAY_HDMI_STATE_HELPER`.

Selections encode helper relationships: bridge connectors select HDMI audio, HDMI CEC, and HDMI state helpers; DP AUX CEC and chardev select DP helper; HDMI state helper selects HDMI audio and generic HDMI helper.

## Control Flow

`DRM_DISPLAY_DP_AUX_BUS` is defined independently and depends on `DRM` plus Open Firmware. Most other options live inside `if DRM_DISPLAY_HELPER`, so the helper module gates their visibility and build participation. Feature symbols then select the lower-level helpers they require.

## Dependencies

The fragment depends on `DRM`, `OF` for the AUX bus, `CEC_CORE` when CEC-related helpers are enabled, and `REF_TRACKER`, `DEBUG_KERNEL`, and `EXPERT` for DP tunnel state debugging.

## Integration Points

This file drives `display/Makefile` object inclusion. Driver Kconfig entries elsewhere select these helper symbols when they need bridge connector creation, DP AUX device nodes, HDMI CEC notifiers, DSC helpers, HDCP helpers, or DP tunneling support.

## Risks

Helper options are tightly coupled through `select`; adding new users without selecting the right lower-level helper can cause missing symbols, while over-selecting can compile unused code into configurations. Debug options must remain tightly guarded because they depend on reference tracking and expert/debug settings.

## Test/Build Signals

Build signals are conditional inclusion of the matching display helper objects. Menuconfig should hide helper-specific options unless `DRM_DISPLAY_HELPER` is enabled, and configurations with DP AUX CEC or HDMI CEC should select `CEC_CORE`.
