# Research: sources/linux/net/ethtool/cmis_fw_update.c

## Purpose
This file implements CMIS module firmware update orchestration on top of the CMIS CDB command engine. It queries firmware-management features, starts a download, writes image blocks through LPL or EPL mechanisms, completes the download, runs the new image, reinitializes CDB state, commits the image, resets the PHY/module, and reports progress through ethtool notifications.

## Important APIs and Data Structures
The top-level API is `ethtool_cmis_fw_update(struct ethtool_cmis_fw_update_params *fw_update)`. Local structures model firmware-management feature replies, start-download payloads, LPL/EPL write-block payloads, and run-image payloads. The important enum is `cmis_cdb_fw_write_mechanism`, selecting LPL, EPL, both, or unsupported writes.

## Control Flow
`ethtool_cmis_fw_update()` initializes CDB state, emits start notification, queries firmware-management features, starts download with image size and vendor data from the beginning of the firmware blob, writes remaining firmware blocks using either LPL or EPL chunking, completes the download, runs the new image and waits for module readiness, frees and recreates CDB state because firmware settings may have changed, commits the image, performs an ethtool PHY reset, and emits completion. Any failure cleans up CDB state and emits an error notification.

## Dependencies
The file depends on `linux/firmware.h`, netdev operation locks, driver `ethtool_ops->reset`, CMIS CDB helpers from `cmis.h`, and module firmware notification helpers from `module_fw.h`. It operates on firmware blobs already obtained by higher-level module firmware code.

## Integration Points
It is the CMIS-specific backend for ethtool module firmware flashing. It integrates with CDB command execution, netlink user notifications, firmware blob lifetime, and device reset behavior.

## Risks
Firmware blob offsets are split between vendor data in the start command and actual block writes, so `start_cmd_payload_size` must be trusted but bounded by protocol payload sizes. LPL max block size depends on negotiated read/write extension; EPL allocates per block and writes through the lower CDB engine. The run-image command resets firmware and requires CDB reinitialization before commit. A failed final reset or commit leaves user space with an error notification but module state may have changed.

## Test and Build Signals
Build coverage comes through `cmis_fw_update.o` under `CONFIG_ETHTOOL_NETLINK`. Runtime signals include start/in-progress/complete notifications, increasing progress offsets during block writes, correct fallback to LPL or EPL according to feature reply, and explicit errors for unsupported write mechanisms or command timeouts.
