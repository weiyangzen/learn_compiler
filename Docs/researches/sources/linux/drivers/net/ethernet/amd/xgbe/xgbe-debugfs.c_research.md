# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-debugfs.c

## Purpose

This file creates per-interface debugfs controls for inspecting and modifying selected AMD XGBE register spaces. It exposes address/value pairs for MAC, XPCS/MDIO, optional XP property registers, optional I2C registers, and optional auto-negotiation CDR workaround booleans.

## Important APIs/Data Structures

- `xgbe_debugfs_init()`, `xgbe_debugfs_exit()`, and `xgbe_debugfs_rename()` are the exported lifecycle functions for the debugfs directory.
- `xgbe_common_read()` formats a register selector or value as `0x%08x\n`; `xgbe_common_write()` parses a hex value from userspace into an unsigned integer.
- File operation tables include `xgmac_reg_addr_fops`, `xgmac_reg_value_fops`, `xpcs_mmd_fops`, `xpcs_reg_addr_fops`, `xpcs_reg_value_fops`, `xprop_reg_addr_fops`, `xprop_reg_value_fops`, `xi2c_reg_addr_fops`, and `xi2c_reg_value_fops`.
- Selector fields in `struct xgbe_prv_data` include `debugfs_xgmac_reg`, `debugfs_xpcs_mmd`, `debugfs_xpcs_reg`, `debugfs_xprop_reg`, and `debugfs_xi2c_reg`.
- Register access uses `XGMAC_IOREAD/IOWRITE`, `XMDIO_READ/WRITE`, `XP_IOREAD/IOWRITE`, and `XI2C_IOREAD/IOWRITE`.

## Control Flow

- `xgbe_debugfs_init()` initializes default selectors, creates a directory named `amd-xgbe-<netdev>`, and creates register selector/value files under it.
- A register address file stores the user's selected offset or MMD/register tuple in `pdata`; the corresponding value file reads or writes the selected hardware register.
- XPCS access is split into an MMD selector, a register selector, and a value file that routes through the driver's MDIO/XPCS access callbacks.
- XP and XI2C files are only created when `pdata->xprop_regs` or `pdata->xi2c_regs` exist.
- CDR workaround booleans are only created when `pdata->vdata->an_cdr_workaround` is set.
- `xgbe_debugfs_exit()` recursively removes the directory, and `xgbe_debugfs_rename()` renames it when the netdev name changes.

## Dependencies

- Kernel debugfs APIs from `<linux/debugfs.h>` and simple file helpers such as `simple_open`, `simple_read_from_buffer`, and `simple_write_to_buffer`.
- Allocation and parsing helpers include `kasprintf`, `kfree`, and `kstrtouint`.
- The file depends on `xgbe-common.h` register access macros and `struct xgbe_prv_data` debugfs fields from `xgbe.h`.
- XPCS read/write depends on the hardware interface's `read_mmd_regs` and `write_mmd_regs` implementation selected by platform data.

## Integration Points

- Driver probe/open lifecycle can call `xgbe_debugfs_init()` after `pdata` register bases and netdev naming are ready.
- Netdev rename handling can call `xgbe_debugfs_rename()` to keep the debugfs directory aligned with the interface name.
- Hardware diagnostics and bring-up workflows use the files to inspect MAC, PCS, property, and I2C state without adding new driver ioctls.
- Debug booleans feed AN CDR workaround behavior in the PHY/auto-negotiation code through fields stored in `pdata`.

## Risks

- Debugfs writes directly modify hardware registers. A bad offset or value can disrupt DMA, MAC, PHY, I2C, or firmware-facing state.
- The helper functions provide no register-range validation; they rely on users having root/debugfs access and knowing valid offsets.
- Selector fields are shared per device and are not protected by locks in this file, so concurrent debugfs users can race address and value operations.
- `xgbe_common_write()` only accepts a single write from offset zero and parses hex. Partial writes or oversized input return errors.
- Access to optional register spaces is guarded at creation time, but stale debugfs handles during teardown still depend on debugfs removal and driver lifetime ordering.

## Test/Build Signals

- Build signal: debugfs file operations must compile with current kernel `struct file_operations` signatures.
- Runtime signal: after init, `/sys/kernel/debug/amd-xgbe-<ifname>/` should contain MAC and XPCS files, plus XP/I2C/CDR entries only when supported.
- Functional signal: writing an address selector and reading the matching value file should return a hex value without kernel warnings.
- Teardown signal: `xgbe_debugfs_exit()` should remove the full directory tree, and rename should update the directory name after netdev renames.
