# Research: sources/linux/sound/soc/codecs/cs35l56-shared-test.c

## Purpose
`cs35l56-shared-test.c` is a KUnit test module for CS35L56 shared speaker-ID helper behavior. It builds faux devices, mock GPIO chips, mock regmaps, and parameterized suites to validate on-chip speaker-ID GPIO configuration/reading, host GPIO speaker-ID reading, vendor/property speaker-ID sources, and invalid GPIO rejection across chip variants and bus regmap configurations.

## Important APIs/Data Structures
- Test fixtures: `struct cs35l56_shared_test_mock_gpio`, `struct cs35l56_shared_test_priv`, and `struct cs35l56_shared_test_param`.
- Cleanup wrappers manage faux devices, regmaps, and software nodes through KUnit actions.
- Mock GPIO support uses `cs35l56_shared_test_mock_gpio_chip` and a software node.
- Mock register access is implemented by `cs35l56_shared_test_reg_read()` and `cs35l56_shared_test_reg_write()` over `cs35l56_shared_test_regmap_bus`.
- Test cases target shared APIs such as `cs35l56_configure_onchip_spkid_pads()`, `cs35l56_read_onchip_spkid()`, `cs35l56_check_and_save_onchip_spkid_gpios()`, and `cs35l56_get_speaker_id()`.
- Suites instantiate L56 B0/B2 over SDW/SPI/I2C and L63 A1 over SDW.

## Control Flow
Each suite initializes a faux amplifier device, allocates `struct cs35l56_base`, assigns type/revision, and creates a mock regmap using the relevant real regmap config. Test-specific parameter arrays supply GPIO lists, pulls, simulated GPIO status bits, and expected speaker IDs. The mock register read path only reports GPIO status for pins configured as GPIO inputs with pad input enabled, allowing tests to verify both pad setup and ID extraction. Host GPIO tests optionally create a mock gpiochip and software-node GPIO references, then call `cs35l56_get_speaker_id()`. Vendor-ID tests use a KUnit static stub for `cs_amp_get_vendor_spkid()`.

## Dependencies
This file depends on KUnit, KUnit static stubs, faux devices, software nodes, GPIO library reachability, regmap, bitfield helpers, random/module infrastructure, and `<sound/cs35l56.h>`. It imports `SND_SOC_CS35L56_SHARED` and `SND_SOC_CS_AMP_LIB`.

## Integration Points
The tests exercise shared CS35L56 helper functions rather than the bus drivers directly, but they run those helpers against the real CS35L56/CS35L63 regmap configurations for SDW/SPI/I2C. They also integrate with the common Cirrus amplifier speaker-ID hook through `cs_amp_get_vendor_spkid()`.

## Risks
The mock regmap only supports selected GPIO/pad/update/status addresses; new helper behavior touching other registers will fail tests with a bad-address assertion. Host GPIO tests are skipped when `CONFIG_GPIOLIB` is not reachable, leaving that path uncovered in such builds. The mock status model assumes only GPIO input plus pad input-enable should expose status, so it may need updates if hardware semantics change. Parameter arrays encode bit-order expectations and could mask bugs if expected ordering changes in shared code.

## Test/Build Signals
The primary signal is KUnit suite execution for `snd-soc-cs35l56-shared-test_*` suites across L56 B0, L56 B2, and L63 A1 variants and SDW/SPI/I2C configs. Failures point to GPIO pad configuration, speaker-ID bit ordering, invalid GPIO validation, software-node/property parsing, vendor hook precedence, or regmap address assumptions. Build requires KUnit and the imported CS35L56 shared/amp-library namespaces.
