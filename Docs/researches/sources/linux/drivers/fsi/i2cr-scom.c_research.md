# Research: sources/linux/drivers/fsi/i2cr-scom.c

## Purpose
- Provides an SCOM character-device front end for SCOM engines reachable through an I2C Responder FSI master.
- Reuses the FSI SCOM engine id while routing transactions through `fsi_master_i2cr_read()` and `fsi_master_i2cr_write()` instead of the generic FSI engine register path.

## Important APIs/Data Structures
- `struct i2cr_scom` stores the child `device`, `cdev`, and owning `struct fsi_master_i2cr`.
- `i2cr_scom_read()` and `i2cr_scom_write()` require exactly one `u64` and use the file offset as a 32-bit SCOM address.
- `i2cr_scom_probe()` validates `is_fsi_master_i2cr()`, allocates a minor with `fsi_get_new_minor()`, and registers `i2cr_scom_fops`.

## Control Flow
- Probe rejects non-I2CR masters with `-ENODEV`, allocates devres-managed state, stores the I2CR master pointer, initializes a child FSI cdev, and publishes `scomN`.
- Reads copy one 64-bit value from the I2CR SCOM read helper to userspace; writes copy one 64-bit value from userspace to the I2CR SCOM write helper.
- Remove deletes the cdev and frees the assigned FSI minor.

## Dependencies
- Depends on the FSI core, private `fsi-slave.h`, and `fsi-master-i2cr.h`.
- Uses `simple_open`, `copy_to_user()`, `copy_from_user()`, and the common `fsi_cdev_type`.
- Binds to compatible `ibm,i2cr-scom` and FSI engine id `0x5`.

## Integration Points
- Bridges the same userspace SCOM access model as `fsi-scom.c` to an I2CR transport.
- Integrates with FSI minor allocation so device naming and permissions match other FSI character devices.
- Relies on the parent slave's master type, making it sensitive to FSI topology setup.

## Risks
- Only `SEEK_SET` changes `f_pos`; `SEEK_CUR` returns the supplied offset without applying it, matching local behavior but potentially surprising callers.
- No raw status ioctl support is provided, so users receive only helper errno results.
- The 64-bit data is copied in native userspace byte order, while transport helpers must define any hardware endian contract.

## Test/Build Signals
- Build success checks private FSI/I2CR helper availability and cdev registration APIs.
- Runtime signals include `scomN` creation only below I2CR masters, successful exact-size reads/writes, and `-EINVAL` on non-eight-byte transfers.
