# Research: sources/linux/drivers/firmware/efi/libstub/tpm.c

## Purpose

This file handles EFI-stub TPM/CC measured-boot support and optional reset attack mitigation. It retrieves firmware event logs into a Linux configuration table and can request firmware memory overwrite on next reboot.

## Important APIs/Data Structures

- `efi_enable_reset_attack_mitigation()` writes `MemoryOverwriteRequestControl` when `CONFIG_RESET_ATTACK_MITIGATION` is enabled.
- `efi_retrieve_eventlog()` locates TCG2 or CC measurement protocols and retrieves event log bounds.
- `efi_retrieve_tcg2_eventlog()` computes log size, accounts for final events, copies logs into `struct linux_efi_tpm_eventlog`, and installs `LINUX_EFI_TPM_EVENT_LOG_GUID`.
- It handles TCG 1.2, TCG 2, and CC event log formats.

## Control Flow

Event-log retrieval first tries the TCG2 protocol and TCG2 format, falls back to TCG 1.2, or tries the CC measurement protocol. If a log exists, it computes the size of the last event, optionally walks final-events entries to record their preboot size, allocates reclaim memory, copies the log, and publishes it as a config table.

## Dependencies

It depends on EFI TCG2/CC protocols, TPM event-size helpers from `<linux/tpm_eventlog.h>`, EFI config-table lookup/installation, and EFI variable wrappers for reset mitigation.

## Integration Points

`efi_stub_common()` and x86 entry call this before ExitBootServices so the kernel can later expose and extend the firmware TPM/CC event log. Reset mitigation integrates with platform firmware support for clearing RAM after unclean shutdowns.

## Risks

Malformed event logs can cause size calculation failures; the code stops final-events parsing if event-size decoding returns zero. Allocation failure loses log handoff but should not stop boot. Reset mitigation writes a firmware variable and may be unsupported or ignored by firmware.

## Test/Build Signals

Runtime signals include presence of the Linux EFI TPM event-log config table, kernel TPM event log visibility, measured initrd/load-options events from helper code, and reset mitigation variable behavior when configured.
