# Research: sources/linux/drivers/fsi/fsi-master-i2cr.h

## Purpose
This header defines the local data structure and helper API for IBM I2C Responder virtual FSI masters.

## Important APIs/Data Structures
`struct fsi_master_i2cr` embeds `struct fsi_master`, a mutex protecting hardware access, and the backing `struct i2c_client`. `to_fsi_master_i2cr()` converts from master to container. The header declares `fsi_master_i2cr_read()` and `fsi_master_i2cr_write()` for raw I2CR operations and provides `is_fsi_master_i2cr()`.

## Control Flow
There is no standalone control flow. The C implementation initializes this structure during I2C probe, FSI callbacks use it for serialized transfers, and clients can test the parent device type to recognize I2CR-backed masters.

## Dependencies
The header depends on I2C core types, mutexes, and `fsi-master.h`.

## Integration Points
It is included by `fsi-master-i2cr.c` and can be included by related I2CR client drivers that need direct I2CR transfers or master identification.

## Risks
`is_fsi_master_i2cr()` infers type from `master->dev.parent->type == &i2c_client_type`, so unusual parent setup would affect detection. Callers of exported read/write helpers must already understand I2CR address and data formatting.

## Test/Build Signals
Compile success confirms type and prototype visibility. Runtime signals are successful container conversion in the implementation and correct identification of I2CR-backed masters.
