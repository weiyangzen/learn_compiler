# Research: sources/linux/drivers/acpi/pfr_update.c

## Purpose
Provides the Platform Firmware Runtime Update miscdevice used to stage, validate, and trigger firmware runtime updates or code injection through an ACPI `_DSM` interface and a firmware-owned communication buffer.

## Important APIs/Data Structures
`struct pfru_device` stores revision, instance index, parent device, and the miscdevice. Important helpers are `query_capability()`, `query_buffer()`, `applicable_image()`, `start_update()`, `pfru_ioctl()`, and `pfru_write()`. The file also uses EFI capsule header structures and `uapi/linux/pfrut.h` request/result structs.

## Control Flow
`acpi_pfru_probe()` verifies the ACPI device supports `_DSM`, allocates an IDA index, initializes default revision state, and registers a miscdevice named `pfruN`. Userspace first discovers capabilities and shared-buffer location via ioctls, then `pfru_write()` copies a candidate capsule into the firmware communication buffer obtained from `_DSM`. Before accepting the write, it parses the capsule layout, identifies code-injection vs driver-update GUIDs, adjusts for EFI header version, and rejects payloads older than firmware-reported runtime versions. Separate ioctls call `_DSM` to stage, activate, or stage-and-activate the update.

## Dependencies
Depends on ACPI `_DSM` with the PFRU GUID, EFI capsule data structures, memory remapping of the shared buffer, the miscdevice subsystem, and the userspace ABI in `uapi/linux/pfrut.h`.

## Integration Points
Binds to ACPI ID `INTC1080` and is intended for a user-mode update agent. It sits between the Linux file/ioctl API and firmware management-mode update services described by the Intel MM OS interface spec referenced in comments.

## Risks
Capsule parsing is version- and layout-sensitive; malformed input or unexpected EFI revisions are rejected, but the parser still depends on firmware/spec compliance. The communication buffer is firmware-owned physical memory, so correctness depends on `_DSM` returning a valid address and size.

## Test/Build Signals
Successful probe creates an `acpi_pfr_updateN` miscdevice. Useful runtime signals are successful `PFRU_IOC_QUERY_CAP`, successful writes returning `len`, and update actions returning zero; debug logs print detailed status and timing on failure/success.
