# Research: sources/linux/drivers/scsi/smartpqi/smartpqi_sis.c

## Purpose
This file implements the Smart Array legacy SIS register interface used before, during, and around PQI mode operation. It waits for controller readiness, sends synchronous SIS mailbox/doorbell commands, initializes the PQI base structure address, controls interrupt mode bits, handles reset/shutdown notifications, and polls firmware triage/logging status.

## Important APIs/Data Structures
The local command format is `struct sis_sync_cmd_params`, carrying SIS mailbox values. `struct sis_base_struct` is the packed DMA structure passed to `SIS_CMD_INIT_BASE_STRUCT_ADDRESS`; `sis_verify_structures()` asserts its firmware ABI offsets and size. Important exported APIs include `sis_wait_for_ctrl_ready()`, `sis_get_ctrl_properties()`, `sis_get_pqi_capabilities()`, `sis_init_base_struct_addr()`, `sis_enable_msix()`, `sis_shutdown_ctrl()`, `sis_pqi_reset_quiesce()`, and `sis_wait_for_fw_triage_completion()`.

## Control Flow
Readiness polling uses `sis_wait_for_ctrl_ready_with_timeout()`, checking `sis_firmware_status` for panic and kernel-up bits until timeout. SIS commands flow through `sis_send_sync_cmd()`: write command and parameters to mailboxes, clear command doorbell, mask interrupts, post `SIS_CMD_READY`, poll controller-to-host doorbell for completion, validate mailbox status, and copy mailbox returns. Capability discovery first verifies required extended properties, then reads PQI limits and config-table placement. Base-structure initialization aligns a temporary buffer, fills error-buffer DMA fields, maps it for DMA, sends its bus address, and unmaps/frees it.

## Dependencies
The file depends on `smartpqi.h` for `struct pqi_ctrl_info`, register layout, error buffer fields, and shutdown reason enums, and on `smartpqi_sis.h` for exported prototypes. Kernel dependencies include PCI DMA mapping, MMIO accessors, delay/sleep helpers, endian unaligned helpers, and `BUILD_BUG_ON`.

## Integration Points
SmartPQI probe/resume/reset paths call these functions to synchronize with controller firmware, switch interrupt modes, initialize PQI error-response buffers, and coordinate crashdump or shutdown handling. Values populated here feed later PQI queue setup.

## Risks
The source shows an extra `{` immediately after `int sis_get_ctrl_properties(...)`, which is a direct compile risk in this subset. SIS command polling uses fixed 30-second command timeouts and MMIO status reads; hardware removal or stuck doorbells return timeout/offline errors. Shutdown writes reason code only if firmware triage is supported.

## Test/Build Signals
`sis_verify_structures()` provides compile-time ABI validation for `struct sis_base_struct`. Runtime validation is readiness timeout behavior, successful SIS property/capability commands, correct DMA map/unmap paths in base-structure setup, and interrupt-mode doorbell completion for MSI-X/INTx enabling.
