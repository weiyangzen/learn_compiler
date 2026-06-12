# Research: sources/linux/sound/hda/codecs/side-codecs/Kconfig

## Purpose
This Kconfig file defines build-time configuration symbols for HDA side-codec support, including Cirrus shared side-codec helpers, CS35L41, CS35L56, TAS2781 side-codec drivers, bus-specific I2C/SPI frontends, component support, and KUnit tests.

## Important APIs/Data Structures
The important configuration symbols are `SND_HDA_CIRRUS_SCODEC`, `SND_HDA_CIRRUS_SCODEC_KUNIT_TEST`, `SND_HDA_SCODEC_CS35L41`, `SND_HDA_SCODEC_COMPONENT`, `SND_HDA_SCODEC_CS35L41_I2C`, `SND_HDA_SCODEC_CS35L41_SPI`, `SND_HDA_SCODEC_CS35L56`, `SND_HDA_SCODEC_CS35L56_I2C`, `SND_HDA_SCODEC_CS35L56_SPI`, `SND_HDA_SCODEC_CS35L56_CAL_DEBUGFS`, `SND_HDA_SCODEC_TAS2781`, `SND_HDA_SCODEC_TAS2781_I2C`, and `SND_HDA_SCODEC_TAS2781_SPI`.

## Control Flow
Hidden core symbols are selected by bus-facing options. For example, CS35L41 I2C/SPI options depend on the corresponding bus, ACPI, EFI, and SND_SOC, then select the CS35L41 side-codec core and ASoC support libraries. CS35L56 options select shared CS35L56 and Cirrus side-codec support and imply serial multi-instantiate. TAS2781 options select TAS2781 common libraries and CRC helpers. The KUnit test option depends on the Cirrus side-codec library, GPIOLIB, and KUnit, and defaults to `KUNIT_ALL_TESTS`.

## Dependencies
The file encodes dependencies on I2C, SPI_MASTER, ACPI, EFI, SND_SOC, KUNIT, GPIOLIB, DEBUG_FS, FW_CS_DSP, generic HDA parser support, regmap IRQ support, ASoC codec libraries, and CRC helpers.

## Integration Points
These symbols drive which objects in the side-codecs `Makefile` are built and which modules are available for HDA controllers and Realtek component binding. Comments warn users that when `SND_HDA=y` and a side-codec bus driver is modular, auto-loading may require the relevant option built in.

## Risks
Incorrect dependency or select relationships can produce missing symbols, unavailable firmware/DSP support, or modules that cannot autoload with a built-in HDA core. The hidden core symbols must remain aligned with Makefile object names. Optional debugfs and KUnit symbols should not force production dependencies.

## Test/Build Signals
Build signals include Kconfig resolution for built-in and modular combinations, successful `allyesconfig`/`allmodconfig` coverage, KUnit test availability when enabled, and side-codec modules linking against selected ASoC, DSP, regmap, and component helpers.
