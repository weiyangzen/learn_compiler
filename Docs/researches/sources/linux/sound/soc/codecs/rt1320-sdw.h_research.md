# Research: sources/linux/sound/soc/codecs/rt1320-sdw.h

## Purpose

`rt1320-sdw.h` is the private definition header for the RT1320/RT1321 SoundWire SDCA driver. It defines device IDs, SDCA functions/entities/controls, sample-rate indexes, version IDs, firmware names and command addresses, firmware parameter structures, power and read/write enums, and the private driver state.

## Important APIs and Data Structures

- `RT1320_DEV_ID` and `RT1321_DEV_ID` identify supported hardware families.
- Register macros name version/device ID registers, power state, patch-version registers, KR0 readiness, DSP ROM version, firmware parameter/command/status addresses, and HiFi version bytes.
- SDCA macros define amp and mic function numbers, PDE/FU/CS/SAPU/PPU entities, controls for sample rate, requested/actual power state, mute, volume, protection, posture, and function status.
- `RT1320_SDCA_RATE_*` constants translate ALSA rates into SDCA sample-frequency indexes.
- `enum rt1320_version_id`, firmware path macros, and RT1320/RT1321 command-address macros drive version-specific initialization and firmware loading.
- `struct rt1320_datafixpoint`, `FwPara_Get_HwSwGain`, and `struct rt1320_paramcmd` describe DSP firmware parameter payloads.
- `enum rt1320_fw_cmdid`, `enum rt1320_power_state`, and `enum rt1320_rw_type` identify firmware commands, DSP power states, and sideband data-transfer modes.
- `struct rt1320_sdw_priv` stores all runtime state for the component, normal/MBQ regmaps, SoundWire slave, IDs, mutes, calibration values, firmware flags, firmware work item, and BRA message.

## Control Flow

The header has no executable control flow. `rt1320-sdw.c` uses these constants and structures for device detection, regmap access filters, SoundWire property setup, SDCA DAPM power transitions, PCM rate programming, control handlers, firmware protocol setup, DSP/BRA/RAE loading, calibration, and PM.

## Dependencies

The header includes Linux regmap, SoundWire, SDW type/register, and ASoC headers. It also includes `../../../drivers/soundwire/bus.h`, which exposes internal SoundWire bus/BRA structures required by the driver.

## Integration Points

- Firmware-loading code selects MCU patch filenames and DSP parameter addresses from this header.
- DAPM and stream code build SDCA control addresses with function/entity/control/channel macros here.
- User controls and calibration paths use `struct rt1320_sdw_priv` fields for persistent state across control calls, PM, and firmware work.
- The DAI IDs `RT1320_AIF1` and `RT1320_AIF2` connect ALSA DAIs to DP1/DP4 and DP8/DP10 SoundWire port routing.

## Risks

- Including an internal SoundWire bus header is a maintenance risk if internal structure names or paths change.
- Firmware and command address constants are chip-version specific; wrong device ID/version handling can write to the wrong DSP memory window.
- `struct rt1320_sdw_priv` centralizes many booleans and calibration values, so control handlers must preserve consistency across runtime PM and async work.
- The typedef name `FwPara_Get_HwSwGain` and packed layout are firmware ABI details; changing them breaks parameter exchange.

## Test and Build Signals

- Compilation of `rt1320-sdw.c` validates public and internal SoundWire dependencies.
- Runtime tests for RT1320 and RT1321 validate device IDs, DAI IDs, SDCA entity IDs, sample-rate indexes, and firmware address constants.
- Firmware/control tests validate the packed parameter structures and command IDs through successful GET/SET_PARAM transactions.
