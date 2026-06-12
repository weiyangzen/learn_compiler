# Research: sources/linux/drivers/firmware/imx/imx-scu-soc.c

## Purpose
Registers an i.MX SoC device using identity, revision, and unique ID queried from SCU firmware.

## Important APIs/data structures
`imx_sc_msg_misc_get_soc_id` and `imx_sc_msg_misc_get_soc_uid` encode SCU MISC RPCs. `imx_scu_soc_init()` builds `soc_device_attribute`.

## Control flow
Initialization obtains the SCU IPC handle, reads the root DT model string, queries SoC ID and UID, maps known ID values to names, formats revision and serial number, and registers a `soc_device`.

## Dependencies
Uses SCU RPC calls, firmware resource IDs, DT root model property, `sys_soc`, and device-managed allocation.

## Integration points
Called by `imx-scu.c` after the SCU IPC driver is initialized.

## Risks
Unknown SoC IDs are reported as `"NULL"`. Failure to read model, ID, UID, or allocate strings aborts SoC registration.

## Test/build signals
Built with `CONFIG_IMX_SCU`. Runtime signal is a populated SoC bus entry with family, machine, soc_id, revision, and serial number.
