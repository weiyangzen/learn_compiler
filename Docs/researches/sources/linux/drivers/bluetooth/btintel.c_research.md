# Research: sources/linux/drivers/bluetooth/btintel.c

## Purpose
`btintel.c` is the shared Intel Bluetooth support layer used by multiple transports, including the generic Intel setup path and the PCIe transport. It owns Intel-specific HCI setup, firmware download, version parsing, boot orchestration, diagnostics, devcoredump support, ACPI/UEFI policy hooks, and event handling for vendor bootloader notifications.

## Important APIs/data structures
- `struct intel_version`, `struct intel_version_tlv`, `struct intel_boot_params`, `struct intel_bootup`, `struct intel_secure_send_result`: wire-format structures used to parse bootloader and runtime metadata.
- `struct btintel_data`: per-HCI private state containing the Intel flag bitmap and optional ACPI reset callback.
- Flag helpers such as `btintel_set_flag()`, `btintel_test_flag()`, `btintel_wait_on_flag_timeout()`: synchronize boot/download state with vendor events.
- Exported setup/control APIs:
  - `btintel_configure_setup()`
  - `btintel_read_version()`, `btintel_version_info()`
  - `btintel_version_info_tlv()`, `btintel_parse_version_tlv()`
  - `btintel_bootloader_setup_tlv()`
  - `btintel_set_diag()`, `btintel_set_bdaddr()`, `btintel_set_quality_report()`
  - `btintel_recv_event()`, `btintel_bootup()`, `btintel_secure_send_result()`
- Firmware helpers:
  - `btintel_download_firmware()`, `btintel_download_fw_tlv()`
  - `btintel_prepare_fw_download_tlv()`
  - RSA/ECDSA/hybrid header send helpers and `btintel_secure_send()`
- Platform policy helpers:
  - `btintel_set_ppag()`
  - `btintel_set_dsbr()`
  - `btintel_set_specific_absorption_rate()`
  - `btintel_set_dsm_reset_method()`

## Control flow
- Entry point is usually `btintel_configure_setup()`, which installs Intel callbacks on `struct hci_dev`.
- `btintel_setup_combined()` is the main setup state machine:
  - sends a compensating `HCI_OP_RESET` for known controller quirks,
  - reads Intel version data with opcode `0xfc05`,
  - distinguishes legacy version format from TLV format,
  - sets common HCI quirks and optional MSFT opcode support,
  - routes legacy ROM devices through `btintel_legacy_rom_setup()`,
  - routes legacy bootloader devices through `btintel_bootloader_setup()`,
  - routes newer TLV devices through `btintel_bootloader_setup_tlv()`.
- Legacy ROM setup:
  - loads `.bseq` firmware patch files,
  - enters manufacturer mode,
  - replays command/event pairs from the file with `__hci_cmd_sync_ev()`,
  - exits manufacturer mode with or without patch activation.
- TLV/bootloader setup:
  - reads boot parameters or OTP metadata,
  - derives firmware names,
  - requests `.sfi` firmware and optional `.ddc` config,
  - transmits signed header fragments and aligned payload fragments,
  - waits for vendor events to clear `INTEL_DOWNLOADING`,
  - performs Intel reset to boot operational firmware,
  - waits for `INTEL_BOOTING`, and on PCIe also `INTEL_WAIT_FOR_D0`,
  - applies DDC, offload, SAR, PPAG, DSBR, FSEQ, and diagnostic configuration.
- `btintel_recv_event()` is the transport-independent event demux:
  - during bootloader mode, vendor event subtype `0x02` drives `btintel_bootup()`,
  - subtype `0x06` drives `btintel_secure_send_result()`,
  - matching diagnostic TLVs are diverted into `btintel_diagnostics()` and devcoredump generation.
- `btintel_hw_error()` and `btintel_shutdown_combined()` handle post-setup recovery/shutdown paths.

## Dependencies
- Linux Bluetooth core: `hci_dev`, `__hci_cmd_sync()`, `hci_recv_frame()`, `hci_devcd_*()`, HCI quirks, codec/offload callbacks.
- Firmware loader: `request_firmware()`, `firmware_request_nowarn()`, `request_firmware_direct()`.
- ACPI and EFI:
  - `_PRR`, `_RST`, `PPAG`, `BRDS`, DSM method calls,
  - `UefiCnvCommonDSBR` EFI variable.
- Optional regmap integration via Intel vendor register read/write commands.
- Common kernel facilities: sk_buffs, wait-on-bit synchronization, timekeeping, endianness helpers, string formatting.

## Integration points
- Declared externally through [`btintel.h`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btintel.h:1).
- Used directly by the PCIe transport in [`btintel_pcie.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btintel_pcie.c:1) for setup, event handling, quality reports, reset semantics, and controller recovery.
- Also designed for other Intel transports not in this subset via exported GPL symbols.
- Installs HCI callbacks (`setup`, `shutdown`, `hw_error`, `set_diag`, `set_bdaddr`, quality-report hooks) that affect Bluetooth core behavior globally for Intel devices.

## Risks
- The file is heavily stateful; boot progress depends on exact flag transitions driven by asynchronous vendor events. Missing or reordered events can wedge setup.
- Firmware filename derivation is spread across legacy and TLV naming paths; new silicon variants can fail setup until naming rules are extended.
- ACPI and EFI policy plumbing is permissive but complex; malformed platform tables can silently disable PPAG/SAR/DSBR behavior or return surprising errors.
- Diagnostic/coredump behavior depends on controller feature bits and vendor event layout; parser drift could lose exception data.
- Several features are transport-sensitive, especially the PCIe-specific D0 wait and reset avoidance in `btintel_reset_to_bootloader()`.
- The `#else` stub section in `btintel.h` does not perfectly mirror the enabled prototypes, so out-of-config compile coverage should be checked when this API surface changes.

## Test/build signals
- Build signal: this file exports many GPL symbols and is meant to compile under `CONFIG_BT_INTEL` or `CONFIG_BT_INTEL_PCIE`; header stubs exist for disabled configs.
- Runtime success signals include:
  - successful `0xfc05` Intel version read,
  - firmware download completion via vendor event `0x06`,
  - boot completion via vendor event `0x02`,
  - FSEQ and version info logs,
  - event mask/DDC application logs.
- Runtime failure signals include explicit logs for unsupported hardware platform/variant, CSS header mismatch, firmware timeout, D0 timeout, and ACPI/EFI policy failures.
- Devcoredump registration and diagnostic event handling are observable signals that debug feature negotiation succeeded.
