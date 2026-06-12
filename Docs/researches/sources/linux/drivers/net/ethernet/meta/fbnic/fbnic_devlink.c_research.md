# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_devlink.c

## Purpose
`fbnic_devlink.c` provides the driver's devlink integration: device allocation and registration, firmware version reporting, PLDM firmware flashing, firmware coredump health reporting, OTP health reporting, and helper reporting hooks.

## Important APIs/Data Structures
- `fbnic_devlink_alloc()`, `fbnic_devlink_free()`, `fbnic_devlink_register()`, and `fbnic_devlink_unregister()` manage the devlink object and initialize `struct fbnic_dev` PCI-derived fields.
- `fbnic_devlink_info_get()` reports running and stored management, bootloader, and UNDI versions plus optional serial number from PCI DSN.
- `fbnic_devlink_flash_update()` drives PLDM image flashing using `fbnic_pldmfw_ops`.
- `fbnic_pldm_match_record()` validates standard PCI PLDM matching and a vendor anti-rollback descriptor.
- `fbnic_flash_component()` handles firmware component transfer through firmware mailbox chunk requests.
- `fbnic_devlink_health_create()` and `fbnic_devlink_health_destroy()` manage firmware and OTP health reporters.
- `fbnic_devlink_fw_report()` and `fbnic_devlink_otp_check()` report health events and mirror messages into firmware log storage when available.

## Control Flow
During allocation, a devlink private `struct fbnic_dev` is created, PCI driver data is set, BAR mappings and PCI capabilities are cached, and the MAC address TCAM boundary is initialized. Devlink info requests format firmware versions from `fbd->fw_cap`. Flash update runs the PLDM parser, matches an image record, checks anti-rollback, starts the target component upgrade, waits for firmware chunk requests, sends chunks, and cancels on errors. Health dump first asks firmware for coredump size, allocates completion storage, reads coredump chunks via mailbox messages, and emits binary data through devlink fmsg. OTP dump reads firmware-side OTP status registers and reports decoded fields.

## Dependencies
- Linux devlink, PLDM firmware update, firmware loading, PCI, and unaligned access APIs.
- `fbnic_fw.h` mailbox transmit/completion APIs for coredump, firmware update, and version formatting.
- `fbnic_tlv.h` data size limits and firmware TLV message contract.
- Device state in `struct fbnic_dev`, especially `fw_cap`, `dsn`, BAR mappings, `fw_reporter`, and `otp_reporter`.

## Integration Points
- Called by PCI probe/remove paths to allocate and register devlink.
- Firmware flashing integrates with mailbox request/response handlers in `fbnic_fw.c`.
- Health reporters integrate with firmware heartbeat/coredump mechanisms and OTP status registers.
- Version strings are shared with ethtool through the same firmware version data.
- Health report messages are also visible through debugfs `fw_log` when logging storage is initialized.

## Risks
- Flash update is an asynchronous firmware-driven protocol; offset/length mismatches, mailbox timeout, or malformed PLDM images must abort cleanly.
- Anti-rollback parsing depends on vendor-defined PLDM descriptor shape and hard-coded string/length checks.
- Coredump reads can allocate memory proportional to firmware-reported dump size; invalid size or chunk state can waste memory or fail reporting.
- The file shows duplicated `case QSPI_SECTION_OPTION_ROM` and duplicated comment lines in the coredump loop, suggesting generated or copy/paste artifacts worth auditing.

## Test/Build Signals
- Build signals require devlink, PLDM firmware, and mailbox APIs to compile together.
- Runtime signals include `devlink dev info` showing firmware versions/serial, PLDM flash progress/status notifications, health reporters named `fw` and `otp`, and successful coredump dumps when firmware provides data.
- Failure paths should be validated with unsupported images, old anti-rollback versions, mailbox timeouts, zero-size coredumps, and OTP status set.
