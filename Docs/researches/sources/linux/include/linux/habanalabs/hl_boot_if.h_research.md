# Research: sources/linux/include/linux/habanalabs/hl_boot_if.h

## Purpose
This header defines the HabanaLabs boot firmware interface shared by the Linux kernel driver and firmware loaders.

## Important APIs/Data Structures
Enums and masks define boot errors, device status bits, boot progress statuses, KMD messages, CPU message status, communication message types, reset causes, commands, status codes, and RAM types. `struct cpu_dyn_regs` maps dynamic firmware communication registers. Communication descriptors/messages include `comms_desc_header`, `comms_msg_header`, `lkd_fw_binning_info`, `lkd_fw_ascii_msg`, `lkd_fw_comms_desc`, and `lkd_fw_comms_msg`. `struct comms_command` and `struct comms_status` pack command/status bitfields. Version reporting uses `hl_module_data` and `hl_component_versions`.

## Control Flow
During boot/loading, the driver reads boot status/error registers, sends KMD or COMMS commands such as prepare descriptor, data ready, execute, reset, goto WFE, or skip BMC, and waits for firmware status acknowledgements. Firmware returns descriptor/message data with dynamic register mappings, version strings, binning data, reserved memory size, and ASCII messages.

## Dependencies
The header is self-contained apart from fixed integer typedefs available in kernel builds and shared `VERSION_MAX_LEN` constants consumed by CpuCP interfaces.

## Integration Points
HabanaLabs boot, reset, firmware update, and diagnostics code use this header to coordinate preboot/uboot/firmware loading and to interpret boot failures. `cpucp_if.h` includes it for version sizing and shared firmware contract.

## Risks
This interface is ABI-sensitive; comments warn to consider ABI when changing register mappings, descriptors, and ASCII message counts. Bitfield packing in `comms_command` and `comms_status` must match firmware. Fatal error masks and enabled bits determine whether devices are usable.

## Test/Build Signals
Build signals include HabanaLabs boot code compilation. Runtime signals include valid communication magic/version checks, descriptor CRC/size validation, boot status progression, correct fatal-error interpretation, command ACK/OK/ERR transitions, and version data bounded by `HL_FW_VERSIONS_FIT_SIZE`.
