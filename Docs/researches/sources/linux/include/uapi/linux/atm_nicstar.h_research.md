# Research: sources/linux/include/uapi/linux/atm_nicstar.h

## Purpose
`atm_nicstar.h` defines private ioctls and buffer-pool structures for the IDT NicStAR ATM adapter.

## Important APIs/Data Structures
Ioctls include `NS_GETPSTAT`, `NS_SETBUFLEV`, and `NS_ADJBUFLEV`. `buf_nr` holds minimum, initial, and maximum buffer counts. `pool_levels` contains buffer-level settings for the adapter's small, large, huge, and iovec pools. Buffer type constants identify each pool.

## Control Flow
Userspace queries pool status, sets buffer levels, or asks the driver to adjust buffer levels through the ATM SAR private ioctl range.

## Dependencies
The header includes `linux/atmapi.h`, `linux/atmioc.h`, and `linux/atmdev.h`.

## Integration Points
It integrates NicStAR adapter tuning tools with the ATM device ioctl framework.

## Risks
Bad buffer thresholds can reduce throughput or cause drops. The ABI is device-specific and should not be used for generic ATM devices.

## Test/Build Signals
Signals include compile coverage, ioctl-number checks, pool-level set/get tests on NicStAR hardware, and validation of invalid thresholds.
