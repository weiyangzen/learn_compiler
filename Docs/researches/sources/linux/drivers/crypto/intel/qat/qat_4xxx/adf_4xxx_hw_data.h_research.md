# Research: sources/linux/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.h

## Purpose
This header defines the 4xxx/401xx/402xx gen4 family constants: engine masks, admin-engine mask, parity/error masks, firmware image names, rate-limiting constants, and the exported hw-data lifecycle functions.

## Important APIs/Data Structures
The important data is the family topology masks, the parity and `SSMFEATREN` masks used for error programming, the `ADF_4XXX_*` and `ADF_402XX_*` firmware object names, and the RL/clock constants.

## Control Flow
There is no runtime flow in the header. The paired source consumes these constants to choose firmware objects, build capability masks, initialize RL state, and set error masks.

## Dependencies
It depends on `linux/units.h` and `adf_accel_devices.h`.

## Integration Points
It is the constant half of the gen4 family contract used by the family driver, the hw-data source, and the common firmware loader.

## Risks
The main risk is stale SKU-specific metadata, especially firmware-object naming and error masks. Those failures usually surface only during later startup or fault handling.

## Test/Build Signals
Signals are successful build inclusion and correct downstream use by the gen4 hw-data code. There are no tests in the header.
