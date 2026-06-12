# Research: sources/linux/drivers/media/dvb-frontends/drxk.h

## Purpose
Public board-facing interface for the Micronas/Trident DRX-K demodulator driver. It defines the configuration structure consumed by `drxk_attach()` and provides a disabled-driver stub when `CONFIG_DVB_DRXK` is unavailable.

## Important APIs/Data Structures
- `struct drxk_config` describes initial hardware wiring and behavior: I2C address, transport stream mode, dynamic clocking, MERR/MVAL config, single-master mode, I2C bridge use, antenna GPIO semantics, MPEG output clock drive strength, I2C chunk size, firmware name, and QAM demodulator parameter count.
- `microcode_name` lets board code select a firmware/microcode file.
- `qam_demod_parameter_count` handles firmware command ABI variation, with zero/default allowing auto-detection.
- `drxk_attach()` returns a `struct dvb_frontend *` when the driver is built, or logs a warning and returns `NULL` in the inline stub.

## Control Flow
This header has no runtime flow beyond the Kconfig-selected attach branch. Board drivers populate `struct drxk_config`, call `drxk_attach()`, and then use the returned frontend through DVB core operations. If `CONFIG_DVB_DRXK` is not reachable, the inline stub logs that the driver is disabled.

## Dependencies
- Includes `<linux/types.h>` for integer and boolean-compatible kernel types and `<linux/i2c.h>` for `struct i2c_adapter`.
- Depends on Kconfig symbol `CONFIG_DVB_DRXK`.
- Refers to `struct dvb_frontend`, which is defined by the DVB media subsystem in implementation/caller context.

## Integration Points
- Used by bridge/card drivers that embed DRX-K demodulators and need to hand platform-specific wiring details to the demod driver.
- The I2C bridge and chunk-size fields integrate with lower-level I2C transfer behavior in the DRX-K implementation outside this source subset.
- Antenna GPIO fields integrate board-level antenna switching with demodulator GPIO numbering.
- Firmware selection and QAM parameter count are explicit integration points between board data, firmware files, and demod command protocol.

## Risks
- Incorrect `adr`, `chunk_size`, or bridge flags can prevent probe or break tuner communication on shared I2C buses.
- Boolean polarity for `antenna_dvbt` is easy to invert because the comment defines both DVB-C and DVB-T meanings.
- Wrong `microcode_name` or `qam_demod_parameter_count` can make firmware loading or QAM setup fail after attach.
- The disabled-driver stub returns `NULL`, so callers must handle optional driver availability.

## Test/Build Signals
- Build signal: board users compile against this header and either link to the real `drxk_attach()` or use the inline stub depending on Kconfig.
- Runtime probe signal: a `NULL` attach result plus the stub warning indicates Kconfig exclusion; real-driver failures would surface through the implementation.
- Functional signal: successful frontend attach, tuner bridge access, antenna GPIO switching, and DVB-C/DVB-T tuning validate the configuration fields.
