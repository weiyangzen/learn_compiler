# Research: sources/linux/drivers/hwtracing/stm/dummy_stm.c

## Purpose
This file provides dummy STM devices for testing the STM class, policy allocation, source linking, and write paths without real hardware.

## Important APIs/data structures
It uses an array of `struct stm_data dummy_stm[DUMMY_STM_MAX]`. Module parameters control `nr_dummies`, `fail_mode`, `master_min`, `master_max`, and `nr_channels`.

## Control flow
Module init validates parameters, allocates names like `dummy_stm.N`, fills STM capabilities and callbacks, and registers each dummy device. `dummy_stm_packet()` accepts packet writes and returns the payload size, optionally trace-printing under local `DEBUG`. `dummy_stm_link()` can fail based on channel bits and `fail_mode`. Exit unregisters devices and frees names.

## Dependencies
The file depends on STM device registration APIs, UAPI STP maximums, module parameters, and optional tracing when `DEBUG` is enabled locally.

## Integration points
It creates STM devices that can be targeted by configfs policies and linked from STM sources. It is built when `CONFIG_STM_DUMMY` is enabled.

## Risks
This device discards data and is not a transport. The failure injection mode can make policy/link tests fail intentionally. Parameter validation prevents out-of-range masters/channels, but large values can still stress allocation paths in the core.

## Test/build signals
Runtime signals include `dummy_stm.N` devices in the STM class, accepted policies, successful writes returning byte counts, and expected failures when `fail_mode` matches allocated channels.
