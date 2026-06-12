# Research: sources/linux/drivers/regulator/dummy.h

## Purpose

`dummy.h` declares the dummy regulator singleton and its initialization function for regulator core code.

## Important APIs and Data Structures

- Forward declaration of `struct regulator_dev`.
- `extern struct regulator_dev *dummy_regulator_rdev` exposes the registered dummy regulator device pointer.
- `void __init regulator_dummy_init(void)` declares the init routine implemented in `dummy.c`.

## Control Flow

This header has no control flow. Including code can call `regulator_dummy_init()` during initialization and read `dummy_regulator_rdev` after registration.

## Dependencies

- Uses `__init`, so includers need kernel init annotations available through surrounding includes.
- Paired with `dummy.c`.

## Integration Points

- Provides the private interface between the regulator core and the dummy regulator implementation.
- Keeps dummy regulator use internal to regulator framework code rather than public consumer APIs.

## Risks

- The global pointer is not accessor-protected by this interface.
- Callers must respect initialization ordering; the pointer is only valid after successful dummy init.

## Test and Build Signals

- Compile users of `dummy.h` with `dummy.c`.
- Initialization tests should check the pointer is non-NULL after `regulator_dummy_init()` on successful faux-device creation.
