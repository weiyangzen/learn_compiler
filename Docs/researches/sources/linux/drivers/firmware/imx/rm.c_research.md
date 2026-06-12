# Research: sources/linux/drivers/firmware/imx/rm.c

## Purpose
Provides legacy SCU Resource Management RPC helpers for ownership queries.

## Important APIs/data structures
Exports `imx_sc_rm_is_resource_owned()` and `imx_sc_rm_get_resource_owner()`. Message structs encode IS_RESOURCE_OWNED and GET_RESOURCE_OWNER requests.

## Control flow
The owned check sends an RPC and returns the firmware-provided boolean from `hdr->func`. The owner query sends an RPC, checks errors, and copies the returned partition number to the caller.

## Dependencies
Depends on `linux/firmware/imx/svc/rm.h` and `imx_scu_call_rpc()`.

## Integration points
Used by platform clients deciding whether Linux owns a SCU-managed resource or which partition owns it.

## Risks
`imx_sc_rm_is_resource_owned()` intentionally ignores RPC return status because firmware is expected to return only 0/1, which can hide transport errors if that assumption is violated.

## Test/build signals
Built with `CONFIG_IMX_SCU`. Runtime tests query known owned and unowned resources and compare partition ownership with firmware configuration.
