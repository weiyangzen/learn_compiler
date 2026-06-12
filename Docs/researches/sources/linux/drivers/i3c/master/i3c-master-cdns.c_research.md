# Research: sources/linux/drivers/i3c/master/i3c-master-cdns.c

## Purpose
This platform driver supports the Cadence I3C master controller, implementing controller initialization, CCC/private transfers, DAA, I2C compatibility, hotjoin, and IBI handling.

## Important APIs/Data Structures
- Register macros define controller configuration, FIFOs, command/response queues, retaining registers, SIR maps, interrupts, timing, and ASF status.
- `struct cdns_i3c_master_caps` stores FIFO and IBI resource depths.
- `struct cdns_i3c_cmd` and `struct cdns_i3c_xfer` model hardware command batches.
- `struct cdns_i3c_i2c_dev_data` stores retaining-register slot ID, IBI slot index, and generic IBI pool.
- `struct cdns_i3c_master` embeds `i3c_master_controller` and holds register base, sysclk, caps, RR slot bitmap, IBI table, transfer queue, hotjoin work, and device data.
- `cdns_i3c_master_ops` provides all required I3C core callbacks.

## Control Flow
Probe allocates state, reads OF match data, maps registers, enables `pclk` and `sysclk`, validates `DEV_ID`, disables interrupts, requests IRQ, reads hardware capability registers, allocates IBI slots, configures thresholds, clears device slots, and registers the I3C master. Bus init selects bus mode, computes I3C/I2C prescalers, programs open-drain/push-pull timing, assigns the master's RR0 address, calls `i3c_master_set_info()`, enables hotjoin-related controller bits, and enables the device. Transfers allocate a command batch, check FIFO limits, write TX data and command FIFO entries, start master command sequence, and complete from IRQ response FIFO handling. DAA preloads free retaining registers with candidate addresses, sends ENTDAA, registers new devices, clears unused slots, sends DEFSLVS, adjusts SCL limits, and enables hotjoin/mastership events. IBI interrupts demux IBI, hotjoin, and mastership requests; hotjoin schedules DAA work.

## Dependencies
- I3C core master APIs and generic IBI pools.
- Platform MMIO, clock, IRQ, OF, spinlock, workqueue, and module APIs.
- FIFO helpers from `internals.h`.

## Integration Points
- Binds to `compatible = "cdns,i3c-master"` with `cdns_i3c_devdata`.
- Device attach/detach maps core descriptors to controller retaining-register slots.
- IBI enable/disable programs `SIR_MAP` entries and uses core ENEC/DISEC helpers.
- Hotjoin is integrated through the I3C core workqueue and DAA flow.

## Risks
- Timing and prescaler calculations can fail with `-ERANGE` or invalid clock rates.
- The file has a function named `cnds_i3c_master_demux_ibis`, a spelling inconsistency that is harmless locally but easy to miss during maintenance.
- IBI error and FIFO overflow handling is limited; some errors only drain data.
- RR slot allocation must match hardware active-device bits and core free-slot bookkeeping.
- Transfer timeout recovery disables/enables the controller and flushes FIFOs, which can disturb concurrent expectations if queue locking is wrong.

## Test/Build Signals
- Build `CONFIG_CDNS_I3C_MASTER`.
- Probe should validate `DEV_ID_I3C_MASTER`, read capability registers, and register the I3C master.
- Test DAA, hotjoin, CCCs, I3C/I2C transfers near FIFO limits, IBI enable/disable/payload delivery, timing calculation with varied `sysclk`, and remove cancellation of hotjoin work.
