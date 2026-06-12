# Research: sources/linux/drivers/fpga/dfl-afu-error.c

## Purpose
- Implements DFL AFU port error reporting, clearing, masking, and error interrupt ioctls.
- Exposes port error registers through a conditional `errors` sysfs group.

## Important APIs/Data Structures
- Register offsets cover port error mask, current error, first error, and first malformed request words.
- `port_err_group`, `port_err_ops`, and `port_err_id_table` are exported to the AFU main driver.
- Sysfs attributes include `errors`, `first_error`, and `first_malformed_req`.
- `port_err_ioctl()` handles error IRQ count and trigger configuration ioctls.

## Control Flow
- Feature init unmasks port errors; feature uninit masks all errors.
- Reading sysfs attributes returns current hardware error state under `fdata->lock`.
- Clearing errors requires the user-provided value to match the current error register, rejects AP6 power state, disables the port, masks errors, clears current and first error registers, unmasks errors, and re-enables the port.
- Attribute visibility depends on whether the port error private feature was enumerated.

## Dependencies
- Depends on DFL feature lookup, AFU port reset helpers `__afu_port_disable()` and `__afu_port_enable()`, MMIO read/write access, sysfs, and DFL IRQ helper ioctls.
- Uses UAPI ioctls from `<linux/fpga-dfl.h>`.

## Integration Points
- Registered as one subfeature driver inside `dfl-afu-main.c`.
- Provides error observability and IRQ setup for userspace AFU management tools.

## Risks
- Error clearing intentionally resets the AFU port, which can disrupt in-flight accelerator work.
- The value-match requirement prevents accidental clears but can race with newly latched errors between user read and write.
- Failure to re-enable the port after clearing can leave the AFU inaccessible.

## Test/Build Signals
- Build signal is successful linkage into `dfl-afu.o`.
- Runtime signals include visible `errors/` sysfs group only when the error feature exists, working IRQ ioctls, and correct mask/unmask behavior around driver bind/unbind.
