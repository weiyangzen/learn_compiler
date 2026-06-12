# Research: sources/linux/drivers/fpga/intel-m10-bmc-sec-update.c

## Purpose
This platform driver provides secure firmware update support for Intel MAX10 BMC based FPGA boards. It exposes security telemetry under sysfs and registers with the firmware upload framework to stage and trigger remote system update flows through MAX10 BMC registers.

## Important APIs/Data Structures
`struct m10bmc_sec` stores device, parent `intel_m10bmc`, firmware upload handle/name, xarray id, cancel flag, and per-board ops. `struct m10bmc_sec_ops` abstracts RSU status extraction for N3000/D5005 versus N6000. `m10bmc_ops` implements firmware upload `prepare`, `write`, `poll_complete`, `cancel`, and `cleanup`. Sysfs security attributes expose flash count, root entry hashes, and canceled CSK bitmaps.

## Control Flow
Probe gets the parent MAX10 BMC, selects board ops from the platform id, allocates a unique `secure-updateN` name, and registers `firmware_upload`. A firmware upload checks size and idle state, optionally locks bulk flash writes, sets firmware state to prepare, requests RSU, waits for ready, writes staging data in 0x4000-byte blocks, signals write done, polls completion, then restores normal firmware state and unlocks. Cancellation is asynchronous only in setting `cancel_request`; synchronous stages perform the register-side cancel.

## Dependencies
The file depends on the MAX10 BMC MFD core, regmap, optional flash bulk ops, firmware upload infrastructure, xarray allocation, and board CSR maps containing doorbell, auth, root-hash, CSK, staging, and counter addresses.

## Integration Points
The driver binds platform ids `n3000bmc-sec-update`, `d5005bmc-sec-update`, and `n6000bmc-sec-update`. It uses `m10bmc_sys_read()`, `m10bmc_sys_update_bits()`, `m10bmc_fw_state_set()`, CSR maps, and optional `flash_bulk_ops` from the parent. It imports namespace `INTEL_M10_BMC_CORE`.

## Risks
RSU flow is stateful and timeout-heavy; incorrect doorbell/status interpretation can leave firmware state or flash locks uncleared. Raw sysfs reads depend on CSR map correctness and endian handling. `flash_count_show()` treats a byte buffer as an unsigned-long bitmap, which assumes alignment and representation tolerated by the kernel bitmap helpers.

## Test/Build Signals
Build signals include MAX10 BMC MFD core and firmware upload support. Runtime signals include `/sys/.../security/*` attributes, a firmware upload device named `secure-updateN`, successful prepare/write/poll transitions, logs for doorbell/auth failures, and cleanup unlocking flash writes after failure or cancellation.
