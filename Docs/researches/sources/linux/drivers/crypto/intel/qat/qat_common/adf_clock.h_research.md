# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_clock.h

## Purpose
This header declares the common AE clock-measurement helper and a coarse wall-clock helper used by other common code.

## Important APIs/Data Structures
Important APIs are `adf_dev_measure_clock()` and `adf_clock_get_current_time()`.

## Control Flow
There is no runtime flow in the header. Families call the exported helper after firmware/admin bring-up if they want a measured frequency instead of a fixed one.

## Dependencies
It depends only on basic kernel types and a forward declaration of `adf_accel_dev`.

## Integration Points
It is the small API boundary between family hw-data and the common clock-measurement implementation.

## Risks
The main risk is misuse before admin firmware timestamp reads are available, because the helper assumes that control plane is already functional.

## Test/Build Signals
Signals are successful inclusion and symbol resolution. There are no tests in the header.
