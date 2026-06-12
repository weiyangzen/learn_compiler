# Research: sources/linux/drivers/fpga/dfl-fme-error.c

## Purpose
- Implements DFL FME global error reporting, clearing, masking, injection controls, and error IRQ ioctls.
- Exposes PCIe, RAS, FME, first, and next error registers through an optional `errors` sysfs group.

## Important APIs/Data Structures
- Register offsets cover FME, PCIe0/1, RAS nonfatal/catfatal, error injection, first error, and next error registers.
- `fme_global_err_group`, `fme_global_err_ops`, and `fme_global_err_id_table` are exported for FME main driver registration.
- Sysfs attributes include `pcie0_errors`, `pcie1_errors`, `nonfatal_errors`, `catfatal_errors`, `inject_errors`, `fme_errors`, `first_error`, and `next_error`.

## Control Flow
- Init unmasks global errors; uninit masks them.
- Store handlers for clearable error registers mask that error source, read current value, clear only if the user-supplied value matches, then restore masks.
- FME error mask handling keeps `MBP_ERROR` masked on feature revision 0 as a hardware workaround.
- Error injection updates only the low injection mask bits.
- Ioctl dispatch supports global error IRQ count and trigger configuration.

## Dependencies
- Depends on DFL feature lookup, MMIO read/write helpers, sysfs, `fdata->lock`, and DFL IRQ helper ioctls.
- Consumed by `dfl-fme-main.c` as a subfeature driver and device group.

## Integration Points
- Provides FME-wide error observability for userspace management tools.
- Error IRQ ioctls connect hardware error features to eventfd/interrupt delivery configured by the DFL core.

## Risks
- Value-match clearing can race with new hardware errors and return `-EINVAL` rather than clearing a changed register.
- Mask restore behavior differs by feature revision due to the MBP workaround.
- Injection sysfs can intentionally trigger error paths and should remain tightly masked to supported bits.

## Test/Build Signals
- Build signal is successful linkage into `dfl-fme.o`.
- Runtime checks include conditional sysfs visibility, clear-on-matching-value behavior, revision-0 MBP masking, and IRQ ioctl handling.
