# Research: sources/linux/drivers/bluetooth/btrtl.h

## Purpose
`btrtl.h` defines the shared Realtek Bluetooth data formats, helper macros, private coredump state, and exported setup APIs consumed by transport drivers. It is the contract between `btrtl.c` and drivers such as `btusb.c`.

## Important APIs/data structures
- Wire-format structures for vendor responses and firmware blobs:
  - `struct rtl_chip_type_evt`
  - `struct rtl_download_cmd`
  - `struct rtl_download_response`
  - `struct rtl_rom_version_evt`
  - `struct rtl_epatch_header` / `struct rtl_epatch_header_v2`
  - `struct rtl_vendor_config` / `struct rtl_vendor_config_entry`
  - `struct rtl_section`, `struct rtl_section_hdr`, `struct rtl_common_subsec`, `struct rtl_sec_hdr`
- Parser helpers:
  - `struct rtl_subsection`: list node used when ordering selected subsections by priority.
  - `struct rtl_iovec`: simple pointer/length cursor used by firmware parsers.
- Runtime/private state:
  - `struct rtl_dump_info`: driver/controller/firmware metadata used for coredumps.
  - `struct btrealtek_data`: per-device private storage containing Realtek flag bits and `rtl_dump_info`.
- Helper macros:
  - `rtl_dev_err/warn/info/dbg` standardize Realtek-prefixed logging.
  - `btrealtek_set_flag`, `btrealtek_get_flag`, `btrealtek_test_flag` access Realtek-private flags in `hci_dev` private memory.
- Exported APIs declared when `CONFIG_BT_RTL` is enabled:
  - `btrtl_initialize()`
  - `btrtl_free()`
  - `btrtl_download_firmware()`
  - `btrtl_set_quirks()`
  - `btrtl_setup_realtek()`
  - `btrtl_shutdown_realtek()`
  - `btrtl_get_uart_settings()`
  - `btrtl_set_driver_name()`

## Control flow
1. Transport driver allocates an `hci_dev` with enough private bytes for `struct btrealtek_data`.
2. Driver uses declarations here to call into `btrtl.c` during setup/shutdown or UART speed negotiation.
3. Firmware parsing in `btrtl.c` interprets blob contents using the packed structs defined here.
4. If `CONFIG_BT_RTL` is disabled, inline stubs replace the setup APIs and let transports compile while surfacing unsupported-operation errors at runtime.

## Dependencies
- Bluetooth core types such as `struct hci_dev`.
- Kernel list and bitmap infrastructure through consumers in `btrtl.c`.
- Compile-time dependency on `CONFIG_BT_RTL` to switch between full declarations and stub implementations.

## Integration points
- `btusb.c` includes this header for Realtek setup hooks and for access to `struct btrealtek_data` flag state.
- Realtek UART transports can use `btrtl_initialize()` and `btrtl_get_uart_settings()` via this header.
- Coredump support relies on the driver storing `struct btrealtek_data` in `hci_dev` private memory so `btrtl.c` helpers can update controller and firmware metadata.

## Risks
- The packed structs mirror vendor-specific binary formats; any field mismatch would corrupt firmware parsing or vendor-event decoding.
- Consumers must allocate the expected private storage before using the flag macros; otherwise `hci_get_priv()` will alias unrelated memory.
- Stub behavior under disabled `CONFIG_BT_RTL` can mask missing configuration until runtime, since the code still compiles cleanly.

## Test/build signals
- Build signal: the dual declaration/stub pattern is the primary compile-time indicator of optional Realtek support.
- Integration signal: successful consumers are those that include the header, allocate `struct btrealtek_data`, and handle stub return codes where `CONFIG_BT_RTL` is off.
- Runtime signal: flags such as `REALTEK_ALT6_CONTINUOUS_TX_CHIP` propagate from `btrtl.c` into transport-specific behavior, especially in `btusb.c`.
