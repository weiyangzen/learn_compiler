# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_ras.h

## Purpose
Declares GEN6 RAS register map, masks, and status bits used by platform-specific error interrupt handlers to classify fatal, correctable, PM, PCIe, ATU, SSM, and parity faults.

## Important APIs/Data Structures
Single outward API is `adf_gen6_init_ras_ops`; the rest are register-offset and bitfield macros such as `ADF_GEN6_ERRSOU*`, `ADF_GEN6_ERRMSK*`, `ADF_GEN6_CPP_CFC_*`, `ADF_GEN6_GENSTS_*`, and masks consumed by low-level RAS code.

## Control Flow
No executable control flow in this header. Runtime users read/write MMIO registers using these constants to unmask interrupts, decode source groups, clear sticky status, and decide whether device reset or halt handling is required.

## Dependencies
Depends on `<linux/bits.h>` for `BIT` and `GENMASK`, and on an external `struct adf_ras_ops` implementation that wires these definitions into device-specific ops tables.

## Integration Points
Feeds the GEN6 RAS implementation and the generic AE interrupt path in `adf_isr.c`, plus sysfs RAS reporting that reflects error counters incremented by those handlers.

## Risks
The large macro surface means stale offsets or wrong masks would silently misclassify hardware faults. Header-only code also offers no compile-time validation that every defined bit is consumed by the implementation.

## Test/Build Signals
Only build signal is successful preprocessing/compilation by the GEN6 RAS implementation. There are no direct tests in this file.
