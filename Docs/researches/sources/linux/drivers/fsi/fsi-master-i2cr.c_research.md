# Research: sources/linux/drivers/fsi/fsi-master-i2cr.c

## Purpose
This I2C driver implements a virtual FSI master for IBM I2C Responder chips. It translates FSI core accesses into I2CR I2C command/data transfers and emulates enough CFAM configuration space for engine discovery.

## Important APIs/Data Structures
`struct fsi_master_i2cr` is defined in the companion header and embeds `struct fsi_master`. `i2cr_cfam[]` is a synthetic CFAM/config table. Public exports `fsi_master_i2cr_read()` and `fsi_master_i2cr_write()` perform raw 64-bit I2CR operations. Helper functions compute parity, command words, status checks, and error/log clearing.

## Control Flow
Probe allocates the master, names it from the I2C adapter number, sets one-link read/write callbacks, initializes the lock, and registers with the FSI core. FSI reads reject nonzero link/id, high addresses, or unsupported sizes; addresses below `0xc00` are served from synthetic CFAM data, while higher addresses call `fsi_master_i2cr_read()` and convert byte order. Writes below `0xc00` are successful no-ops; other writes convert byte order and call `fsi_master_i2cr_write()`.

## Dependencies
The driver depends on I2C core APIs, OF matching, mutex serialization, trace events, and the FSI master ABI.

## Integration Points
It binds to `ibm,i2cr-fsi-master`. Other code can identify this master with `is_fsi_master_i2cr()` and can use exported raw I2CR read/write helpers.

## Risks
Synthetic CFAM data must stay consistent with what FSI core and clients expect to discover. The bridge supports only one link, slave ID 0, small access sizes, and low CFAM address space. I2C status errors require clearing status/error/log commands and can return `-EREMOTEIO`.

## Test/Build Signals
Runtime signals include I2C probe, FSI master registration, CFAM emulation discovery, successful two-message I2C read transfers, full-size write sends, and clean I2CR status traces.
