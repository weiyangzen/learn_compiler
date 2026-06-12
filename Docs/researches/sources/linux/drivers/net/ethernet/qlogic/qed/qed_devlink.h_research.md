# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_devlink.h

## Purpose
`qed_devlink.h` is the small public header for the QED devlink integration implemented in `qed_devlink.c`. It declares registration, unregister, firmware health reporter lifecycle, and fatal-error reporting entry points.

## Important APIs/Data Structures
- `qed_devlink_register(struct qed_dev *cdev)` allocates and registers a devlink instance for a QED device.
- `qed_devlink_unregister(struct devlink *devlink)` unregisters and frees the devlink instance.
- `qed_fw_reporters_create(struct devlink *devlink)` creates devlink health reporters for firmware fatal events.
- `qed_fw_reporters_destroy(struct devlink *devlink)` destroys the health reporters.
- `qed_report_fatal_error(struct devlink *dl, enum qed_hw_err_type err_type)` reports a firmware or hardware fatal event to devlink health.

## Control Flow
- A caller includes this header during probe/remove wiring.
- Probe obtains a `struct devlink *` by calling `qed_devlink_register` after creating a `struct qed_dev`.
- Fatal error paths pass the devlink pointer and hardware error type to `qed_report_fatal_error`.
- Remove and error-unwind paths call `qed_devlink_unregister`, which also covers reporter destruction.

## Dependencies
- Includes `<linux/qed/qed_if.h>` for `struct qed_dev` and `enum qed_hw_err_type`.
- Includes `<net/devlink.h>` for `struct devlink`.
- Relies on `qed_devlink.c` for the actual private devlink data structure and reporter implementation.

## Integration Points
- This header is consumed by QED core probe, remove, and error-reporting paths that need devlink without knowing health reporter internals.
- The fatal reporter connects hardware error detection to user-visible devlink health diagnostics and recovery.
- Devlink registration exposes driver information and runtime parameters managed in `qed_devlink.c`.

## Risks
- The header does not expose ownership rules beyond function names; callers must pair register/unregister correctly and avoid reporting through a freed devlink pointer.
- `qed_report_fatal_error` accepts a devlink pointer rather than `qed_dev`, so call sites must keep the correct association.
- Reporter create/destroy are public even though normal callers should usually use the register/unregister wrappers; direct misuse could double-create or double-destroy reporters.

## Test/Build Signals
- Header build coverage should confirm all including files see `struct qed_dev`, `struct devlink`, and `enum qed_hw_err_type`.
- Probe/remove tests should ensure each successful `qed_devlink_register` has exactly one `qed_devlink_unregister`.
- Fault-injection tests should verify fatal-error reporting is ignored safely when reporter creation failed.
