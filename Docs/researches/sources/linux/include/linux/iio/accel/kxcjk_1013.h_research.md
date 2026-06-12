# Research: sources/linux/include/linux/iio/accel/kxcjk_1013.h

## Purpose
This header defines platform data for the KXCJK-1013 accelerometer family.

## Important APIs/Data Structures
`struct kxcjk_1013_platform_data` carries an `iio_mount_matrix` so board code can describe sensor orientation relative to the system.

## Control Flow
There is no runtime control flow. A device instantiation path supplies the platform data and the accelerometer driver reads the mount matrix during probe or channel setup.

## Dependencies
It includes `linux/iio/iio.h` for the IIO mount matrix type.

## Integration Points
KXCJK-1013 accelerometer driver probe and IIO channel metadata use this header to publish orientation information to consumers.

## Risks
Incorrect mount matrix data leads to wrong axis interpretation. The header is small, so most risk is in consumers assuming platform data is present when firmware properties may be used instead.

## Test/Build Signals
Build the KXCJK accelerometer driver. Runtime signals include probe with platform data and correct mount-matrix exposure through IIO metadata.
