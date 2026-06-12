# Research: sources/linux/drivers/usb/storage/cypress_atacb.c

## Purpose
This file implements `ums-cypress`, a usb-storage subdriver that emulates SAT ATA pass-through on Cypress USB/ATA bridges supporting ATACB. It lets ATA_12 and ATA_16 SCSI commands be translated to Cypress vendor-specific ATACB commands while ordinary SCSI commands pass through transparently.

## Important APIs/Data Structures
The key function is `cypress_atacb_passthrough()`, installed as `us->proto_handler` when supported. It rewrites ATA pass-through commands into a 16-byte vendor command whose first bytes identify the Cypress ATACB command. It uses `scsi_eh_save` when issuing an internal register-read command to build ATA return-descriptor sense data.

USB ID and unusual-device tables are generated from `unusual_cypress.h`. `cypress_host_template` and `cypress_driver` connect the subdriver to usb-storage module registration.

## Control Flow
Non-ATA_12/ATA_16 commands are forwarded to `usb_stor_transparent_scsi_command()`. ATA pass-through commands are copied aside, validated for supported protocol and fields, translated into ATACB register bytes, and sent through the transparent command path. Unsupported multiple-count, unsupported protocol, unsupported LBA48 high bytes, and SET_FEATURES transfer-mode commands are rejected with invalid-CDB sense.

When the CK_COND bit is set and no critical transport error occurred, the driver performs a follow-up ATACB register read and formats descriptor sense data containing ATA taskfile register values. The original SCSI command buffer is restored before return.

## Dependencies
The file depends on SCSI command definitions, SCSI error-handling helpers, ATA constants, usb-storage protocol/scsiglue/debug headers, and the Cypress unusual-device include.

## Integration Points
`cypress_probe()` uses `usb_stor_probe1()` and then selects the protocol handler. It filters out CY7C68300 A-revision devices by checking default descriptor string indices; those fall back to plain transparent SCSI. Supported devices are named `"Transparent SCSI with Cypress ATACB"` and continue through `usb_stor_probe2()`.

## Risks
The ATA-to-ATACB mapping is intentionally limited and excludes some LBA48 and transfer-mode operations. Sense construction contains a noted gap around translating ATA status/error into SCSI sense. The A-revision filter relies on descriptor index values, so descriptor changes can misclassify support.

## Test/Build Signals
Build signals are `CONFIG_USB_STORAGE_CYPRESS_ATACB` module compilation. Runtime signals include transparent SCSI behavior for normal commands, ATA_12/ATA_16 pass-through success, invalid-CDB sense for unsupported pass-through variants, CK_COND descriptor-sense generation, and fallback behavior on non-ATACB bridge revisions.
