# Research: sources/linux/drivers/i2c/busses/i2c-designware-amdpsp.c

## Purpose
This file provides AMD PSP-mediated arbitration for DesignWare I2C buses shared between x86 host software and AMD Platform Security Processor firmware. It installs lock callbacks so every DesignWare register access and I2C bus lock can acquire/release PSP bus ownership.

## Important APIs/Data Structures
`enum psp_i2c_req_type` models acquire/release requests, and `struct psp_i2c_req` wraps a PSP request header plus request type. Static global state tracks the current PSP device, access count, semaphore timestamp, mailbox failure state, mutex, and delayed release work. `i2c_dw_amdpsp_probe_lock_support()` is the exported integration hook called from the platform DesignWare probe path.

## Control Flow
Probe support first checks CCP/PSP reachability, `ARBITRATION_SEMAPHORE`, singleton binding, mailbox type based on PCI root device ID, and PSP platform-access readiness. If valid, it assigns adapter `lock_ops` and core `acquire_lock`/`release_lock`. `psp_acquire_i2c_bus()` increments a reference count, bypasses PSP if mailbox failed or already acquired, otherwise sends `PSP_I2C_REQ_ACQUIRE`, stores the acquisition time, and schedules deferred release. `psp_release_i2c_bus()` decrements the count and releases immediately only after all users leave and the reservation timer has expired. The delayed worker releases the bus once no transfer is pending.

## Dependencies
It depends on AMD PSP platform access APIs, PSP doorbell/mailbox APIs, PCI root-device detection, workqueues, mutexes, and DesignWare core hooks. Cezanne uses `psp_send_platform_access_msg()`, while later platforms use `psp_ring_platform_doorbell()`.

## Integration Points
The hooks are consumed by `i2c-designware-platdrv.c` through the semaphore callback table. It also overrides adapter-level `lock_bus`, `trylock_bus`, and `unlock_bus` to wrap Linux I2C bus locking with PSP ownership.

## Risks
The file uses global singleton state, so it supports only one PSP-managed I2C instance. On PSP communication failure it deliberately assumes exclusive host use and stops contacting PSP, which preserves host I2C functionality but risks firmware contention. Reference counting and delayed release must stay balanced across nested adapter locks and internal DesignWare register locks.

## Test/Build Signals
Build requires reachable CCP/PSP symbols. Runtime signals include probe message "I2C bus managed by AMD PSP", successful lock callback installation, PSP acquire/release debug logs, no underflow of `psp_i2c_access_count`, and correct behavior across write-wait-read compound client operations.
