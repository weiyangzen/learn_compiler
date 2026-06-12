# Research: sources/linux/drivers/hwmon/pmbus/ibm-cffps.c

## Purpose
This PMBus driver supports IBM Common Form Factor power supplies, including CFFPS1 and CFFPS2 variants. It maps manufacturer status bits into standard PMBus status, exposes extra debugfs data, and registers a PSU LED class device.

## Important APIs/Data Structures
- `struct ibm_cffps` stores version, I2C client, input-history buffer, debugfs entry indexes, LED name/state, and `led_classdev`.
- `ibm_cffps_read_byte_data()` maps `STATUS_MFR_SPECIFIC` fault bits into standard VOUT, IOUT, temperature, and fan status.
- `ibm_cffps_read_word_data()` augments `STATUS_WORD` and exposes virtual 12VCS voltage monitor data.
- Debugfs callbacks expose input history, max power, CCIN, firmware version, and writable `on_off_config`.
- `ibm_cffps_info[]` describes CFFPS1 and CFFPS2 page capabilities.

## Control Flow
Probe determines the version from match data or by reading CCIN and manufacturer ID, updates the client name for unknown-version matches, installs PMBus platform flags, and registers PMBus. It then optionally allocates extension state, registers an LED class device that writes `CFFPS_SYS_CONFIG_CMD`, and creates debugfs files. Runtime PMBus callbacks fold manufacturer-specific status into common PMBus status registers; debugfs reads lock PMBus and force page 0 before issuing extra commands.

## Dependencies
- Uses I2C SMBus and raw I2C transfers, PMBus core locking/page APIs, debugfs, LED class, jiffies constants, OF matching, and bitfield helpers.
- Kconfig depends on `LEDS_CLASS`.
- Imports the `PMBUS` namespace.

## Integration Points
- Binds through `ibm_cffps1`, `ibm_cffps2`, or version-autodetected `ibm_cffps`, plus matching OF compatibles.
- Integrates with hwmon via PMBus, LED subsystem for PSU identify/control, and debugfs for vendor fields.
- Uses `PMBUS_SKIP_STATUS_CHECK | PMBUS_NO_CAPABILITY` platform flags.

## Risks
- Version autodetection relies on CCIN version/revision and manufacturer ID heuristics.
- Debugfs raw input-history reads exceed SMBus block size and therefore require careful PMBus locking and raw I2C transfer behavior.
- LED writes and debugfs `on_off_config` alter PSU state.
- Optional LED/debugfs allocation failure intentionally does not fail PMBus probe.

## Test/Build Signals
- Build with `CONFIG_SENSORS_IBM_CFFPS` and LED class support.
- Runtime validation should cover CFFPS1, CFFPS2, and autodetected devices; status-bit mapping; LED on/off/blink behavior; debugfs reads; and PMBus page locking around vendor accesses.
