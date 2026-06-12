# Research: sources/linux/drivers/bluetooth/btintel.h

## Purpose
`btintel.h` is the shared contract for Intel Bluetooth support code. It defines Intel-specific version/boot structures, feature flags, TLV identifiers, helper macros for per-device state bits, and the public function surface used by transport drivers such as PCIe.

## Important APIs/data structures
- Versioning and boot metadata:
  - `struct intel_version`
  - `struct intel_version_tlv`
  - `struct intel_boot_params`
  - `struct intel_bootup`
  - `struct intel_secure_send_result`
  - `struct intel_reset`
- Feature/config data:
  - `struct intel_debug_features`
  - `struct intel_offload_use_cases`
  - `struct btintel_cp_ddc_write`
  - `struct btintel_sar_inc_pwr`
- Public per-device private data:
  - `struct btintel_data` with `flags` bitmap and `acpi_reset_method` callback.
- Bit/flag helpers:
  - `btintel_set_flag()`, `btintel_clear_flag()`, `btintel_wake_up_flag()`
  - `btintel_test_flag()`, `btintel_test_and_clear_flag()`
  - `btintel_wait_on_flag_timeout()`
- Public API declarations:
  - address/diagnostic helpers (`btintel_check_bdaddr()`, `btintel_set_bdaddr()`, `btintel_set_diag()`)
  - version/setup helpers (`btintel_read_version()`, `btintel_bootloader_setup_tlv()`, `btintel_configure_setup()`)
  - event helpers (`btintel_recv_event()`, `btintel_bootup()`, `btintel_secure_send_result()`)
  - firmware and debug helpers (`btintel_load_ddc_config()`, `btintel_set_quality_report()`, `btintel_print_fseq_info()`)
- Register/variant constants:
  - CNVi/CNVr IDs, image-type codes, firmware ID length, boot flags, PPAG command, TLV type IDs.

## Control flow
- This header does not execute logic itself, but it defines the state model that `btintel.c` and `btintel_pcie.c` follow.
- Transport drivers allocate `struct btintel_data` in HCI private storage and then use the flag macros to coordinate firmware download, boot, and D0 transitions.
- The `#if IS_ENABLED(CONFIG_BT_INTEL) || IS_ENABLED(CONFIG_BT_INTEL_PCIE)` block exposes the real API when Intel support is built.
- The `#else` block supplies inline `-EOPNOTSUPP`/`-ENODEV` stubs so callers can compile without Intel support selected.

## Dependencies
- Bluetooth core types such as `struct hci_dev`, `bdaddr_t`, and `struct sk_buff`.
- `regmap` for the optional register access API.
- Kernel bitops/wait-bit infrastructure for the flag macros.
- Endianness and packed-layout conventions matching the Intel vendor HCI protocol.

## Integration points
- Included by [`btintel.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btintel.c:1) as the main implementation contract.
- Included by [`btintel_pcie.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btintel_pcie.c:1) to reuse setup logic, event helpers, and the Intel private state layout.
- Any other Intel transport driver can call the exported APIs and rely on the stubbed fallbacks when the feature is disabled.

## Risks
- This file centralizes the binary layout of vendor command/event payloads. Any mismatch with firmware expectations will break parsing in multiple translation units at once.
- The flag enum ordering is part of the synchronization contract; inserting or reordering bits can break wait/wake behavior if callers assume stable semantics.
- The disabled-config inline stubs are hand-maintained. Their signatures can drift from the enabled declarations; `btintel_download_firmware()` already differs in the stub signature, which is a maintenance risk for compile coverage.
- New hardware variants require updates in constants and possibly in naming or policy logic outside the header.

## Test/build signals
- Build signal: consumers should compile both with Intel support enabled and disabled, because the header provides distinct real/stub surfaces.
- Static validation targets:
  - structure size/packing expectations for vendor HCI payloads,
  - consistency between declaration and stub signatures.
- Runtime signal: correct behavior in `btintel.c` and `btintel_pcie.c` depends on these layouts matching firmware and on HCI private storage being large enough for `struct btintel_data`.
