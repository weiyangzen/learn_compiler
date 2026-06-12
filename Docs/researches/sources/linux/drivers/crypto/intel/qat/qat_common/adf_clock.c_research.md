# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_clock.c

## Purpose
This file implements common AE clock measurement by comparing firmware timestamps against wall-clock deltas measured in the kernel. It retries around admin-message latency, derives a frequency, and clamps the result into family-supplied bounds.

## Important APIs/Data Structures
Important APIs are `adf_dev_measure_clock()` and `adf_clock_get_current_time()`. The key internal helper is `measure_clock()`, which performs the two-sample timing algorithm around `adf_get_fw_timestamp()`.

## Control Flow
The algorithm samples kernel time before and after a firmware timestamp request, rejects samples with too much admin latency, sleeps for a fixed interval, samples again, and derives a frequency from the firmware delta and elapsed wall time. The public wrapper clamps the result and warns if it fell outside the family’s expected range.

## Dependencies
It depends on the admin timestamp helper and on kernel time/math APIs.

## Integration Points
It is the shared implementation behind family `measure_clock` callbacks installed by older hw-data files.

## Risks
The main risks are admin-latency sensitivity and limited precision: the function is intentionally approximate and can time out under a slow or wedged device.

## Test/Build Signals
Signals are explicit timeout and out-of-range warnings plus successful exported-symbol use by family hw-data. There are no self-tests.
