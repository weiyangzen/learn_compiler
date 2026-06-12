# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_gnss.c

## Purpose
`ice_gnss.c` connects ICE hardware with an onboard u-blox GNSS receiver. It registers a Linux GNSS device, reads NMEA/UBX raw data from the receiver over AdminQ-backed I2C polling, writes user commands to the receiver, and detects whether GNSS hardware is present.

## Important APIs/Data Structures
- `ice_gnss_init()` allocates `struct gnss_serial`, starts a kthread worker, registers a `struct gnss_device`, and sets `ICE_FLAG_GNSS`.
- `ice_gnss_exit()` deregisters the GNSS device, clears the flag, cancels delayed work, destroys the kthread worker, and frees state.
- `ice_gnss_is_module_present()` checks timestamp ownership, netlist GPS support, and PCA9575 presence GPIO.
- `struct gnss_serial` stores the PF back pointer, `kthread_worker`, and delayed read work.
- `ice_gnss_ops` implements GNSS subsystem callbacks: `open`, `close`, and `write_raw`.
- `ice_gnss_do_write()` writes UBX command bytes over I2C in chunks compatible with the u-blox write limitation.

## Control Flow
1. `ice_gnss_init()` calls `ice_gnss_struct_init()` to allocate state and create an `ice-gnss-*` worker thread.
2. It then calls `ice_gnss_register()` to allocate/register a GNSS device with type `GNSS_TYPE_UBX`; on success it stores `pf->gnss_dev` and sets `ICE_FLAG_GNSS`.
3. When userspace opens the GNSS character device, `ice_gnss_open()` queues `ice_gnss_read()` immediately.
4. `ice_gnss_read()` checks that the PF is valid and GNSS is enabled, reads the u-blox data-length register, allocates a page buffer, reads available data in `ICE_MAX_I2C_DATA_SIZE` chunks, inserts it into the GNSS raw buffer with `gnss_insert_raw()`, and requeues itself.
5. `ice_gnss_close()` cancels delayed read work.
6. `ice_gnss_write()` validates length and state, then delegates to `ice_gnss_do_write()`.

## Dependencies
- Linux GNSS subsystem APIs: `gnss_allocate_device()`, `gnss_register_device()`, `gnss_insert_raw()`, and associated device operations.
- Linux kthread worker APIs for periodic polling.
- ICE AdminQ I2C helpers: `ice_aq_read_i2c()` and `ice_aq_write_i2c()`.
- ICE topology constants and PCA9575 helpers for module detection.
- GNSS constants from `ice_gnss.h`, including u-blox address/register values and polling delays.

## Integration Points
- Enabled through `CONFIG_GNSS` via declarations in `ice_gnss.h`.
- Stores runtime state on `struct ice_pf` fields `gnss_serial` and `gnss_dev`.
- Uses `ICE_FLAG_GNSS` to prevent open/read/write after teardown.
- Detection depends on time-sync ownership and the device netlist, tying GNSS availability to PTP/timing hardware configuration.

## Risks
- The worker requeues itself even after read errors; cleanup must clear `ICE_FLAG_GNSS` and cancel work synchronously to prevent use-after-free.
- I2C write chunking avoids one-byte writes because the implementation cannot perform them; changing constants can reintroduce invalid single-byte writes.
- `ice_gnss_read()` limits a read burst to `PAGE_SIZE`; larger pending GNSS buffers require later polling cycles.
- GNSS detection can fail if timestamp function ownership, netlist GPS indication, or PCA9575 GPIO state is stale or unavailable.
- `ice_gnss_struct_init()` sets `pf->gnss_serial` before worker creation succeeds; `ice_gnss_init()` handles failure by returning without setting the flag, but teardown paths must tolerate partially initialized state.

## Test/Build Signals
- Build requires `CONFIG_GNSS` and ICE I2C/AdminQ helpers.
- Runtime validation requires hardware with an internal GNSS module: open/close of the GNSS device, periodic reads producing raw data, writes of multi-byte UBX commands, and clean module unload/reset.
- Error-path signals include AdminQ I2C read/write debug messages, short `gnss_insert_raw()` warnings, registration failure logs, and `ICE_FLAG_GNSS` preventing operations after teardown.
