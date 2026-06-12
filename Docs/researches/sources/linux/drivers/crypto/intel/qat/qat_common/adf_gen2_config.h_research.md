# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen2_config.h

## Purpose
This header declares the generation-2 device configuration entrypoint used by other QAT code.

## Important APIs/Data Structures
- Includes `adf_accel_devices.h` to make `struct adf_accel_dev` available.
- Declares `int adf_gen2_dev_config(struct adf_accel_dev *accel_dev);`.

## Control Flow
The header itself has no logic. It exposes a single top-level function that triggers the config-population flow implemented in `adf_gen2_config.c`.

## Dependencies
The only direct dependency is the device definition header needed for the function signature.

## Integration Points
This is the public interface that lets generation-specific or probe-time code request the standard gen2 configuration population path.

## Risks
The interface is narrow, so most risk is semantic: callers must know that successful return implies config database mutation and `ADF_STATUS_CONFIGURED` being set.

## Test/Build Signals
The include guard and single declaration suggest a stable internal API header. Build coverage comes from any object that calls into gen2 configuration setup.
