# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_fw.h

## Purpose
`fbnic_fw.h` declares the firmware mailbox data structures, completion payloads, firmware capability model, firmware version helpers, public mailbox/firmware APIs, firmware self-test codes, QSPI section IDs, heartbeat timing, and TLV message/attribute IDs used by fbnic firmware communication.

## Important APIs/Data Structures
- `struct fbnic_fw_mbx` tracks mailbox readiness, head/tail positions, and per-descriptor message/DMA mappings.
- `struct fbnic_fw_ver` and `struct fbnic_fw_cap` store running/stored firmware versions, commit strings, BMC MAC data, BMC flags, link info, active slot, and anti-rollback version.
- `struct fbnic_fw_completion` combines message type, completion, refcount, result, and union payloads for coredump, firmware update, QSFP, and TSENE responses.
- Public functions declare mailbox lifecycle, polling, completion management, message transmitters, heartbeat, coredump, firmware upgrade, QSFP, sensor, log, RPC MAC sync, self-test, and version formatting.
- `fbnic_mbx_wait_for_cmpl()` wraps `wait_for_completion_timeout()` with `FBNIC_MBX_RX_TO_SEC`.
- `fbnic_mk_full_fw_ver_str()` and `fbnic_mk_fw_ver_str()` format packed version fields.
- TLV message ID enums define host capability, ownership, heartbeat, coredump, update, QSFP, TSENE, logs, and RPC MAC sync protocol messages.

## Control Flow
This header itself has no runtime body except inline wait/version helpers. It defines the shared contract used by firmware transport and by callers that allocate a completion, transmit a request, wait for completion, inspect the typed union payload, clear the completion slot, and drop the reference.

## Dependencies
- Linux completion, Ethernet address, kref through implementation usage, and integer type APIs.
- `fbnic_csr.h` indirectly for version bit masks used by formatting macros.
- `struct fbnic_tlv_msg` from the TLV layer and `struct fbnic_dev` from the core driver.

## Integration Points
- `fbnic_fw.c` implements every declared mailbox and firmware protocol API.
- `fbnic_irq.c` uses mailbox bringup, polling, flush, and cleanup APIs.
- `fbnic_devlink.c` uses firmware version state, QSPI section IDs, firmware update messages, coredump messages, and completion allocation.
- `fbnic_ethtool.c` uses firmware version formatting, mailbox self-test, and QSFP read APIs.
- `fbnic_fw_log.c` uses log message transmit and firmware version thresholds.

## Risks
- Completion union payload sizes must match allocation sizes from callers; flexible arrays require careful `__fbnic_fw_alloc_cmpl()` use.
- Message IDs and attribute IDs are firmware ABI; changing values breaks interoperability.
- Version string formatting depends on `FBNIC_FW_VER_MAX_SIZE` matching ethtool firmware version length.
- The self-test code enum values are user-observable through ethtool test results.

## Test/Build Signals
- Build catches mismatches between declarations and `fbnic_fw.c` definitions or callback users.
- Runtime signals include successful mailbox negotiation, heartbeat, coredump, firmware update, QSFP, sensor, logging, and ethtool self-test workflows.
- ABI validation requires firmware that supports the declared TLV message IDs and expected response attributes.
