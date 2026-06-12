# Research: sources/linux/drivers/fsi/fsi-scom.c

## Purpose
- Implements the FSI SCOM client driver for IBM FSI engines with engine id `0x5`.
- Exposes SCOM/XSCOM read, write, raw access, and reset operations to userspace through an FSI character device named `scomN`.

## Important APIs/Data Structures
- `struct scom_device` owns the `fsi_device`, child `device`, `cdev`, serialization `mutex`, and `dead` removal flag.
- Low-level helpers `__get_scom()` and `__put_scom()` program `SCOM_CMD_REG`, `SCOM_DATA0_REG`, `SCOM_DATA1_REG`, and read `SCOM_STATUS_REG`.
- Indirect helpers handle form0/form1 address encodings through `XSCOM_ADDR_IND_FLAG`, `XSCOM_ADDR_INF_FORM1`, and the `XSCOM_DATA_IND_*` fields.
- User-facing operations are `scom_read()`, `scom_write()`, `scom_ioctl()`, and ioctls `FSI_SCOM_CHECK`, `FSI_SCOM_READ`, `FSI_SCOM_WRITE`, and `FSI_SCOM_RESET`.

## Control Flow
- `scom_probe()` allocates state, pins the parent FSI device, allocates an FSI minor, initializes the character device, and publishes it with `cdev_device_add()`.
- Normal reads and writes require exactly eight bytes, lock `scom->lock`, reject removed devices, and call `get_scom()` or `put_scom()` at the current file offset.
- Raw ioctls bypass the high-level errno conversion and return PIB/interface status in `struct scom_access`; masked raw writes perform read-modify-write.
- Removal marks the device dead under the lock, deletes the cdev, frees the FSI minor, and drops the embedded device reference.

## Dependencies
- Depends on the FSI core APIs, `fsi_device_read()`, `fsi_device_write()`, `fsi_get_new_minor()`, and `fsi_cdev_type`.
- Uses UAPI definitions from `<uapi/linux/fsi.h>` for SCOM status, reset, and ioctl payload contracts.
- Uses big-endian register access conversions because the SCOM register file is accessed as BE32 words.

## Integration Points
- Binds through both Open Firmware compatible `ibm,fsi2pib` and the FSI engine id table.
- Provides the traditional `/dev/fsi/.../scomN`-style userspace interface consumed by service tooling for POWER SCOM operations.
- Shares minor allocation and cdev typing with the wider FSI subsystem.

## Risks
- Error handling is status-register sensitive; confusing FSI2PIB interface errors with PIB response codes would return misleading errno values.
- Form1 indirect reads are explicitly unsupported and return `-ENXIO`, so callers must know which XSCOM forms are legal.
- File offsets are cast into SCOM addresses; invalid offsets can trigger hardware errors rather than local validation.
- Removal races are controlled by `scom->lock`, but open file descriptors remain able to enter operations and must observe `dead`.

## Test/Build Signals
- Build success checks the FSI driver, cdev, UAPI ioctl, and module registration interfaces.
- Runtime signals include successful creation of `scomN`, correct eight-byte read/write behavior, raw ioctl status reporting, and reset ioctl effects.
- Useful regression coverage exercises direct SCOM, indirect form0 read/write, invalid form1 read, protection/parity/abort status paths, and device removal with open file descriptors.
