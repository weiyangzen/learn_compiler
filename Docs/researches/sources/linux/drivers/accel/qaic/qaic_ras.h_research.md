# Research: sources/linux/drivers/accel/qaic/qaic_ras.h

## Purpose
Declares the small public registration API for the QAIC RAS auxiliary MHI driver.

## Important APIs/Data Structures
Exports `qaic_ras_register()` and `qaic_ras_unregister()`. No data structures are defined here.

## Control Flow
This header contains declarations only; all runtime behavior is in `qaic_ras.c`.

## Dependencies
Depends only on basic header inclusion order and the implementation object being linked into the QAIC driver.

## Integration Points
Included by `qaic_drv.c`, which calls the register/unregister functions during module init/exit.

## Risks
Minimal; the main concern is keeping the declared API synchronized with the implementation.

## Test/Build Signals
Successful compilation means the register/unregister symbols match `qaic_ras.c`. Runtime validation is indirect through `qaic_drv.c` module init logging.
