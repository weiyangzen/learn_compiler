# Research: sources/linux/drivers/media/tuners/qt1010_priv.h

## Purpose
This private header defines QT1010 implementation constants, register-operation encoding, and private state used only by the QT1010 driver.

## Important APIs/Data Structures
- The large register-comment block documents observed register defaults and inferred meanings for frequency, operation, and initialization registers.
- `QT1010_STEP`, `QT1010_MIN_FREQ`, `QT1010_MAX_FREQ`, and `QT1010_OFFSET` define tuning arithmetic used by `qt1010_set_params()`.
- Operation constants `QT1010_WR`, `QT1010_RD`, and `QT1010_M1` encode write, read, and measurement operations.
- `qt1010_i2c_oper_t` is the compact operation tuple used by static initialization/tuning scripts.
- `struct qt1010_priv` stores public config, I2C adapter, measured initialization bytes for registers 1f/20/25, and cached frequency.

## Control Flow
The header has no executable flow. Its constants and operation encoding drive the dispatch loops in `qt1010_init()` and `qt1010_set_params()`.

## Dependencies
- Included after `qt1010.h`, which provides `struct qt1010_config`.
- Uses kernel/DVB integer unit macros such as `kHz` and `MHz` through included DVB headers.

## Integration Points
- Private to `qt1010.c`; external board drivers should include `qt1010.h` instead.
- The `qt1010_i2c_oper_t` encoding is central to the register scripts in the C file.
- Cached measurement fields are populated during init and reused during later tuning.

## Risks
- Register meanings are mostly inferred, so constants are fragile and hard to validate against a datasheet.
- The fixed offset and 125 kHz step intentionally trade unknown hardware precision for known Windows-driver behavior.
- Because this is a private header, changes must remain synchronized with the operation dispatch logic in `qt1010.c`.

## Test/Build Signals
- Build failures would surface as missing constants/types in `qt1010.c`.
- Runtime validation is indirect through successful initialization measurement and frequency tuning.
