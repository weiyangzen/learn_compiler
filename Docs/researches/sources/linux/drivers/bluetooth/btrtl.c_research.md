# Research: sources/linux/drivers/bluetooth/btrtl.c

## Purpose
`btrtl.c` is the shared Realtek Bluetooth support layer used by transport drivers such as USB and UART glue. It identifies the controller variant, loads the matching firmware and optional config blob from `rtl_bt/`, parses Realtek patch formats, downloads the selected image over vendor HCI commands, and applies controller-specific HCI quirks and coredump hooks.

## Important APIs/data structures
- `struct id_table`: static identification database keyed by LMP subversion, HCI revision/version, bus type, and optional chip type. It also carries firmware/config filenames and capability flags.
- `struct btrtl_device_info`: per-initialization working state containing the matched `id_table` entry, ROM version, loaded firmware/config buffers, selected project ID, key ID, and parsed subsection list for v2 patch files.
- `btrtl_initialize()`: main identification and resource-loading entry point. It reads version registers, may trigger a “drop firmware” vendor command to switch from incompatible stock firmware, loads `.bin` assets, and exposes Microsoft vendor extension support where applicable.
- `btrtl_download_firmware()`: dispatches to the appropriate setup path, then registers devcoredump support.
- `btrtl_setup_realtek()` / `btrtl_shutdown_realtek()`: transport-facing convenience wrappers for setup and reset-on-shutdown.
- `rtlbt_parse_firmware()` and `rtlbt_parse_firmware_v2()`: parse legacy EPATCH and `RTBTCore` v2 firmware layouts, validate project IDs, and extract the patch subsection matching the ROM ECO / security key.
- `rtl_download_firmware()`: fragments the final image into `RTL_FRAG_LEN` chunks and sends vendor opcode `0xfc20`.
- `btrtl_get_uart_settings()`: reads Realtek vendor config entries to derive controller baud rate, device baud token, and hardware flow-control requirement for UART transports.

## Control flow
1. `btrtl_setup_realtek()` calls `btrtl_initialize()`.
2. `btrtl_initialize()` reads Realtek vendor registers and/or `HCI_OP_READ_LOCAL_VERSION`, optionally reads chip type and ROM version, matches `ic_id_table`, loads firmware and config blobs, and records capabilities such as Microsoft extension opcode support.
3. `btrtl_download_firmware()` chooses the download path:
   - RTL8723A uses the raw firmware body.
   - Newer chips use `rtlbt_parse_firmware()` to select the controller-specific patch payload and append config data if present.
4. `rtl_download_firmware()` pushes fragments with vendor HCI commands, then re-reads local version for logging.
5. `btrtl_set_quirks()` enables transport-visible quirks such as simultaneous discovery, WBS, broken feature-page handling, or Microsoft address filtering.
6. `btrtl_free()` releases firmware buffers and parsed subsection metadata.
7. On shutdown, `btrtl_shutdown_realtek()` sends `HCI_OP_RESET` because the vendor stack expects a reset before close.

## Dependencies
- Linux firmware loader via `request_firmware()`.
- Bluetooth core sync command helpers such as `__hci_cmd_sync()`, `__hci_cmd_send()`, `hci_set_quirk()`, `hci_set_msft_opcode()`, `hci_set_hw_info()`, and devcoredump helpers.
- `btrtl.h` for Realtek packet/config structures and exported declarations.
- Kernel list management and memory helpers for subsection parsing.
- Transport drivers must provide an initialized `struct hci_dev` and enough private space for `struct btrealtek_data`.

## Integration points
- `btusb.c` calls `btrtl_set_driver_name()`, `btrtl_setup_realtek()`, and `btrtl_shutdown_realtek()` for USB Realtek devices.
- UART-oriented Realtek transports can call `btrtl_initialize()` and `btrtl_get_uart_settings()` to negotiate baud rate and flow control from config blobs.
- The file exports `btrtl_initialize`, `btrtl_free`, `btrtl_download_firmware`, `btrtl_set_quirks`, `btrtl_setup_realtek`, `btrtl_shutdown_realtek`, `btrtl_get_uart_settings`, and `btrtl_set_driver_name`.
- Coredump metadata is funneled through `struct btrealtek_data` stored in `hci_dev` private memory.

## Risks
- Firmware compatibility is heavily table-driven; a missing or stale `ic_id_table` entry leaves devices unidentified or causes the wrong firmware/config pair to load.
- Patch parsing is format-sensitive. Invalid signatures, truncated metadata, missing project IDs, or missing chip-specific subsections all fail setup.
- The “drop firmware” retry path assumes vendor opcode `0xfc66` flips the controller into a version that standard drivers can use; failures there can strand the device mid-init.
- Config loading is conditional on `key_id` and `config_needed`. Required config absence is fatal for some UART variants.
- UART baud extraction depends on vendor config offset `0x0c`; malformed config content breaks host/controller speed synchronization.

## Test/build signals
- Build signals: `#if IS_ENABLED(CONFIG_BT_RTL)` provides real implementations only when Realtek support is enabled; otherwise inline stubs from `btrtl.h` return `-EOPNOTSUPP`/`-ENOENT`.
- Module signals: numerous `MODULE_FIRMWARE()` declarations document the expected runtime assets.
- Runtime success signals: logs for identified hardware, ROM version, selected key ID, firmware/config sizes, and final firmware version after download.
- Runtime failure signals: explicit errors for version read mismatches, missing firmware/config files, invalid EPATCH structure, unsupported project IDs, and failed vendor commands.
