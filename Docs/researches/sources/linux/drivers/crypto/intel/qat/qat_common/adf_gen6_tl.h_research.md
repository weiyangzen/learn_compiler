# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen6_tl.h

## Purpose
Describes the GEN6 telemetry DMA layout and associated sizing/constants used by the generic telemetry subsystem.

## Important APIs/Data Structures
Declares `adf_gen6_init_tl_data` and exposes layout constants such as `ADF_GEN6_TL_LAYOUT_SZ`, register block sizes, maximum slice counts, ring-pair capacity, and conversion factors.

## Control Flow
Header-only structural description. Layout structs model the firmware-populated telemetry DMA buffer so offset macros in the debugfs/telemetry stack can address fields precisely.

## Dependencies
Uses `<linux/types.h>` and shared `struct adf_tl_hw_data` declarations from the generic telemetry layer.

## Integration Points
Paired with `adf_gen6_tl.c`; included by GEN6 device code and telemetry helpers to compute offsets into the DMA snapshot buffer.

## Risks
Any struct packing or field-order mismatch versus firmware breaks every derived offset. The header centralizes that risk but cannot itself validate it at runtime.

## Test/Build Signals
Compilation of `offsetof`-based macros and successful telemetry decoding are the practical signals.
