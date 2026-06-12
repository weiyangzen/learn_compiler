# Research: sources/linux/drivers/gpu/drm/bridge/adv7511/Kconfig

## Purpose
This Kconfig file controls the Analog Devices ADV7511/ADV7513/ADV7533/ADV7535 HDMI bridge driver and optional audio/CEC features.

## Important APIs/Data Structures
`DRM_I2C_ADV7511` is the main tristate driver symbol. `DRM_I2C_ADV7511_AUDIO` enables HDMI audio codec integration when SND_SOC is present. `DRM_I2C_ADV7511_CEC` enables HDMI CEC support and defaults to yes when the main driver is selected.

## Control Flow
Selecting the main symbol pulls in DRM KMS helper, regmap I2C, MIPI DSI, display helpers, bridge connector support, and HDMI state helper support. The optional symbols add SND SoC HDMI codec and DRM HDMI CEC helper dependencies.

## Dependencies
The main driver depends on OF. Audio depends on the main driver and SND_SOC. CEC depends on the main driver.

## Integration Points
The symbols gate object inclusion in the ADV7511 Makefile and compile-time feature blocks in `adv7511.h`, `adv7511_audio.c`, and `adv7511_cec.c`.

## Risks
Optional features alter bridge ops through compile-time macros; disabled audio/CEC must leave null-safe function pointers. The main option selects MIPI DSI because ADV7533/7535 share the driver.

## Test/Build Signals
Build combinations should cover main-only, main plus audio, main plus CEC, and all features. Runtime signals include HDMI bridge attach, audio infoframe setup when enabled, and CEC adapter registration when enabled.
