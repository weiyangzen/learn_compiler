# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_utils.c

## Purpose
This file provides ATL2 firmware utility glue: selecting/initializing the ATL2 firmware operations implementation and performing a firmware soft reset through the MCP boot register protocol.

## Important APIs/Data Structures
The exported functions are `hw_atl2_utils_initfw` and `hw_atl2_utils_soft_reset`. Internal boot constants identify firmware version family, RBL status bits, boot failure bits, boot success bits, and reboot/fast-boot request bits. `hw_atl2_mcp_boot_complete` is the local poll predicate.

## Control Flow
`hw_atl2_utils_initfw` reads the ATL2 firmware version, selects `aq_a2_fw_ops` even on unexpected version while logging the mismatch, assigns `self->aq_fw_ops`, calls firmware init, and marks `ATL_HW_CHIP_ANTIGUA`. `hw_atl2_utils_soft_reset` clears host request interrupt state, writes a reboot request, waits for boot start, waits for boot completion or host boot request, checks failure bits, rejects dynamic firmware load requests, and reinitializes the selected firmware ops if present.

## Dependencies
The file depends on Linux polling helpers, `hw_atl2_utils_get_fw_version` and `aq_a2_fw_ops` from `hw_atl2_utils_fw.c`, MIF boot helpers from `hw_atl2_llh.c`, and common logging/version helpers from the Atlantic driver.

## Integration Points
`hw_atl2_ops.hw_prepare` points at `hw_atl2_utils_initfw`, and ATL2 reset paths call `hw_atl2_utils_soft_reset`. The firmware ops selected here drive later link, statistics, power, and flow-control operations.

## Risks
Unexpected firmware versions are logged but still accepted, which may expose incompatible shared-buffer layouts. Soft reset relies on hard-coded boot status bits and timeouts. Dynamic firmware load is explicitly not implemented, so host boot requests become hard failures. Fast-start behavior changes boot request bits when `AQ_CFG_FAST_START` is defined.

## Test/Build Signals
Build confirms the ATL2 firmware ops symbol is linked. Runtime signals include trace output showing detected firmware version, successful boot-start and boot-complete polling, no firmware failure bits, and successful re-entry into `self->aq_fw_ops->init`.
