# Research: sources/linux/drivers/bluetooth/btqca.c

## Purpose
Provides shared Qualcomm Atheros Bluetooth controller support focused on UART bring-up: SoC version discovery, firmware/NVM selection and TLV download, optional BDADDR programming, build-info retrieval, logging disablement, and final controller reset.

## Important APIs/data structures
- Version and identity helpers: `qca_read_soc_version()`, `qca_read_fw_build_info()`, and `qca_read_fw_board_id()`.
- Download pipeline: `qca_tlv_check_data()`, `qca_tlv_send_segment()`, `qca_download_firmware()`, and `qca_inject_cmd_complete_event()`.
- Setup entry point: `qca_uart_setup()`.
- Address helpers: `qca_set_bdaddr_rome()` and `qca_set_bdaddr()`.
- Reset/shutdown helpers: `qca_send_reset()`, `qca_send_pre_shutdown_cmd()`, and `qca_disable_soc_logging()`.
- `struct qca_fw_config` carries the current file name, TLV type, user baud rate, inferred download mode, and BDADDR content extracted from NVM.

## Control flow
- `qca_read_soc_version()` sends the Qualcomm EDL patch-version command and parses either a vendor-specific event or a command-complete payload depending on the SoC generation.
- `qca_uart_setup()` computes a ROM-derived firmware variant, chooses a rampatch filename, downloads that patch, waits briefly, optionally reads a board ID, chooses an NVM file name, downloads NVM, disables SoC logging on newer chips, registers Microsoft vendor opcode support for selected families, performs `HCI_RESET`, optionally reads firmware build info, and finally validates whether a BDADDR property should override the controller’s NVM-provided address.
- `qca_download_firmware()` requests the selected file, copies it into mutable memory, lets `qca_tlv_check_data()` inspect and patch the contents, then emits up to 243-byte TLV segments while honoring per-file download-mode rules about whether vendor events or command-complete events are skipped.
- `qca_tlv_check_data()` is the central mutation point. It detects ELF patch files versus TLV patch/NVM files, decodes metadata, enables in-band sleep and deep sleep bits in NVM tags, adjusts UART baud-rate fields, and captures the BDADDR contained in the NVM payload.
- If a chipset suppresses command-complete events during download, `qca_inject_cmd_complete_event()` fabricates one back into the HCI core to avoid spurious command-timeout handling.

## Dependencies
- Bluetooth synchronous HCI command/event helpers and HCI capability setters.
- Linux firmware loader plus `vmalloc` for mutable copies of firmware/NVM files.
- Shared Qualcomm constants and packed protocol structures defined in `btqca.h`.

## Integration points
- Exported helpers are intended for transport drivers such as UART and SMD integrations.
- The file is transport-neutral at the byte-stream level: it assumes callers provide a live `struct hci_dev` and a working command channel.
- Filename selection integrates with board-specific NVM naming conventions, including board IDs, ROM versions, and chip-manufacturer variants.

## Risks
- The firmware/NVM parser mutates downloaded buffers in place, so malformed files or unexpected tag lengths can break setup or produce partially altered images.
- Download-mode handling is chip-specific and subtle; missing the need to inject a synthetic command-complete event would cause misleading higher-level timeouts.
- Filename fallback rules are historical and inconsistent across SoC families, especially around WCN6750/WCN6855 naming, so adding a new variant is error-prone.
- The setup path assumes the HCI command channel remains healthy through long download sequences and an immediate reset; partial failures can leave the controller with new firmware but incomplete NVM programming.

## Test/build signals
- Build signals include the exported symbols and the `CONFIG_BT_QCA` header gating that either exposes the real API or stubs it out.
- Runtime success signals include valid SoC/version reads, successful patch and NVM segment transfers, a succeeding `HCI_RESET`, optional build-label retrieval, and final `QCA setup on UART is completed`.
- Runtime failure signals include size/packet mismatches, failed firmware requests, TLV parse errors, board-ID read failures, BDADDR read mismatches, and explicit command-sync error logs.
