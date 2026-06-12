# Research: sources/linux/drivers/nvmem/imx-ocotp-scu.c

## Purpose
This file implements an i.MX8 SCU-mediated OCOTP NVMEM provider using SCU RPC reads and SMCCC writes.

## Important APIs/data structures
`struct ocotp_devtype_data` describes SoC type, register count, and regions flagged as ECC or holes. `struct ocotp_priv` stores device, match data, and SCU IPC handle. `imx_sc_msg_misc_fuse_read` models the SCU RPC message. Provider callbacks are `imx_scu_ocotp_read()` and `imx_scu_ocotp_write()`.

## Control flow
Probe gets the SCU handle, match data, fills config size as `4 * nregs`, and registers a read/write NVMEM device named `imx-scu-ocotp`. Reads round the byte count to words, lock a global mutex, skip hole regions as zero, read each other word through `imx_scu_call_rpc()`, copy requested bytes, and unlock. Writes allow exactly one 32-bit word, reject holes, check ECC regions are still zero before programming, and invoke `arm_smccc_smc()` with `IMX_SIP_OTP_WRITE`.

## Dependencies
The driver depends on IMX SCU firmware APIs, ARM SMCCC, platform/OF matching, NVMEM provider APIs, and global mutex serialization.

## Integration points
It binds to `fsl,imx8qxp-scu-ocotp` and `fsl,imx8qm-scu-ocotp`. It enables legacy fixed OF cells, making SCU fuse words available through normal NVMEM consumers.

## Risks
OTP writes are irreversible. ECC regions are only allowed to be programmed once and are checked by reading existing value, but races are serialized only inside this driver. Hole map accuracy is critical. The config uses `stride = 1` with `word_size = 4`, so callers can request byte offsets but writes must be full words.

## Test/build signals
Build signals require `CONFIG_NVMEM_IMX_OCOTP_SCU`, `IMX_SCU`, and `HAVE_ARM_SMCCC`. Runtime signals include SCU handle acquisition, successful RPC fuse reads, hole reads returning zero, ECC write rejection when already programmed, and SMCCC write return status propagation.
