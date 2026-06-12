# Research: sources/linux/sound/soc/rockchip/Kconfig

## Purpose
This file declares the Kconfig menu and build-time feature switches for Rockchip ASoC controller and machine drivers.

## Important APIs/Data Structures
The menu is gated by `COMPILE_TEST || ARCH_ROCKCHIP` and `HAVE_CLK`. Controller symbols include `SND_SOC_ROCKCHIP_I2S`, `SND_SOC_ROCKCHIP_I2S_TDM`, `SND_SOC_ROCKCHIP_PDM`, `SND_SOC_ROCKCHIP_SAI`, and `SND_SOC_ROCKCHIP_SPDIF`. Machine symbols include `SND_SOC_ROCKCHIP_MAX98090`, `SND_SOC_ROCKCHIP_RT5645`, `SND_SOC_RK3288_HDMI_ANALOG`, and `SND_SOC_RK3399_GRU_SOUND`.

## Control Flow
Kconfig has no runtime control flow. Selecting a tristate symbol enables the matching object in the Makefile and pulls in required controller, codec, DMAEngine PCM, IEC958, rational arithmetic, or display/audio codec dependencies through `select`.

## Dependencies
Controller options generally select `SND_SOC_GENERIC_DMAENGINE_PCM`; PDM also selects `RATIONAL`, and SPDIF selects `SND_PCM_IEC958`. Machine drivers depend on I2C/GPIOLIB and, for RK3399 GRU, SPI. They select the Rockchip I2S controller plus the specific codec drivers they need.

## Integration Points
This file feeds `sources/linux/sound/soc/rockchip/Makefile` through `CONFIG_...` variables. It also defines the dependency contract between machine drivers and codec/controller modules, ensuring common board options bring in the lower-level Rockchip I2S support.

## Risks
Using `select` can force codec/controller symbols on without surfacing all indirect runtime requirements. Missing dependencies here become link or probe failures later. The menu covers Rockchip SAI/SPDIF too, even though those files are outside this work item, so edits must preserve unrelated options.

## Test/Build Signals
Expected build signals are successful `olddefconfig`/`menuconfig` resolution and Makefile inclusion of the corresponding `snd-soc-rockchip-*` modules when each symbol is `y` or `m`. `COMPILE_TEST` should allow cross-architecture compile coverage when clock support is available.
