# Research: sources/linux/include/ufs/ufs.h

## Purpose
This internal kernel header defines UFS protocol constants, query identifiers, descriptor offsets, feature bits, power modes, UPIU response layouts, regulator info, and discovered device state.

## Important APIs/Data Structures
It defines UPIU transaction codes, task management functions, query flag/attribute/descriptor IDs, descriptor parameter offsets, WriteBooster/HID/HPB feature bits, exception masks, query opcodes/results, power modes, `utp_cmd_rsp`, `utp_upiu_rsp`, `ufs_vreg`, `ufs_vreg_info`, and `ufs_dev_info`.

## Control Flow
The UFS host driver builds UPIUs using these constants, sends query requests to read descriptors/attributes/flags, decodes responses into `ufs_dev_info`, and uses power/feature state to select runtime behavior.

## Dependencies
It includes Linux bitops/types/time64, SCSI BSG UFS UAPI structures, and asserts sizes of UPIU protocol structs imported from UAPI.

## Integration Points
It integrates with `ufshcd.h`, `ufshci.h`, SCSI UFS BSG support, regulator management, WriteBooster, HPB, RPMB, HID, and exception-event handling.

## Risks
Protocol offsets and struct sizes are wire ABI; incorrect changes break device communication. Feature flags vary by UFS spec version and vendor quirks, so capability checks must guard all use.

## Test/Build Signals
Signals include static assertions passing, UFS probe reading descriptors successfully, correct LUN discovery, query commands returning expected result codes, and feature toggles working on supported devices.
