# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_fw.c

## Purpose
`fbnic_fw.c` implements the firmware mailbox transport and firmware TLV protocol handlers. It owns mailbox descriptor rings, DMA mapping, completion slots, firmware capability negotiation, heartbeat tracking, coredump requests, firmware update chunk exchange, QSFP EEPROM reads, TSENE sensor reads, firmware log parsing, mailbox self-test, RPC MAC sync, and firmware version formatting.

## Important APIs/Data Structures
- Mailbox descriptor helpers `__fbnic_mbx_wr_desc()`, `__fbnic_mbx_invalidate_desc()`, and `__fbnic_mbx_rd_desc()` access firmware mailbox descriptors.
- Public mailbox lifecycle functions include `fbnic_mbx_init()`, `fbnic_mbx_clean()`, `fbnic_mbx_poll()`, `fbnic_mbx_poll_tx_ready()`, and `fbnic_mbx_flush_tx()`.
- Completion APIs include `fbnic_mbx_set_cmpl()`, `fbnic_mbx_clear_cmpl()`, `__fbnic_fw_alloc_cmpl()`, `fbnic_fw_alloc_cmpl()`, and `fbnic_fw_put_cmpl()`.
- Firmware transmit APIs cover test, ownership, heartbeat, coredump info/read, firmware start/write, QSFP read, TSENE read, log enable, and RPC MAC sync messages.
- Parser tables such as `fbnic_fw_tlv_parser` map firmware message IDs to TLV index arrays and parse callbacks.
- `struct fbnic_fw_completion` stores result state and response payloads for mailbox transactions.

## Control Flow
Mailbox initialization clears local state, configures interrupt auto-clear behavior, and resets Rx/Tx descriptor rings. Polling processes Tx completions, then Rx descriptors completed by firmware, parses TLV messages, and recycles Rx pages back to the firmware. Readiness polling repeatedly resets the Tx descriptor ring until firmware signals, enables DMA for both rings, sends host capability request, and waits for an acceptable firmware version. Transmit functions allocate TLV messages, add attributes, optionally install a completion slot, DMA-map the page into the Tx mailbox, and rely on later poll/IRQ parsing to complete waiters. Parser callbacks update device state or completion payloads and signal completions.

## Dependencies
- Linux DMA mapping, completions, krefs, bitfield helpers, delays, Ethernet helpers, and device logging.
- `fbnic.h` for device state, BAR accessors, mailbox arrays, locks, firmware capability storage, and heartbeat fields.
- `fbnic_tlv.h` for TLV allocation, parsing, attribute helpers, parser descriptors, and `TLV_MAX_DATA`.
- CSR mailbox, interrupt, PUL DMA, and firmware version macros from `fbnic_csr.h`/`fbnic_fw.h`.
- Firmware log storage through `fbnic_fw_log_write()`.

## Integration Points
- `fbnic_irq.c` drives `fbnic_mbx_poll()` from the firmware MSI-X handler and calls readiness/flush/clean during mailbox bringup and teardown.
- `fbnic_devlink.c` uses coredump and firmware update mailbox APIs.
- `fbnic_ethtool.c` uses mailbox self-test and QSFP EEPROM reads.
- `fbnic_hwmon.c` ultimately depends on TSENE reads through MAC sensor hooks.
- MAC/RPC synchronization uses `fbnic_fw_xmit_rpc_macda_sync()` to tell firmware about host filter state.

## Risks
- Mailbox DMA descriptor ordering and completion-slot locking are subtle; races can cause lost completions, stale DMA mappings, or wedged firmware communication.
- `fbnic_mbx_poll_tx_ready()` uses firmware version as readiness state and disables Tx mailbox if firmware is older than `MIN_FW_VER_CODE`.
- Coredump and firmware update protocols validate offsets/lengths; any mismatch must cancel or return an error to avoid corrupt firmware update state.
- Historical firmware logs are version-gated because older firmware can overflow mailbox messages.
- The source snapshot has suspicious duplicated braces/lines in several functions, which may indicate generated corruption or require build verification.

## Test/Build Signals
- Build signals require all TLV IDs, attribute IDs, CSR macros, and completion fields to line up.
- Runtime signals include mailbox ready within timeout, valid firmware capability response, successful heartbeat progression, ethtool mailbox self-test success, devlink coredump reads, firmware flash progress, QSFP page reads, TSENE sensor reads, and firmware log entries reaching debugfs.
- Fault tests should cover firmware absence, old firmware, DMA map failure, mailbox full, timeout, malformed TLV responses, and flush while completions are pending.
