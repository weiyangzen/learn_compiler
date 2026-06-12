# Research: sources/linux/drivers/nfc/Makefile

## Purpose
This Makefile maps NFC device-driver Kconfig symbols to the subdirectories and objects that implement them.

## Important APIs/Data Structures
The important build variables are `obj-$(CONFIG_NFC_FDP)`, `obj-$(CONFIG_NFC_PN544)`, `obj-$(CONFIG_NFC_MICROREAD)`, `obj-$(CONFIG_NFC_PN533)`, `obj-$(CONFIG_NFC_MEI_PHY)`, `obj-$(CONFIG_NFC_SIM)`, `obj-$(CONFIG_NFC_PORT100)`, `obj-$(CONFIG_NFC_MRVL)`, `obj-$(CONFIG_NFC_TRF7970A)`, `obj-$(CONFIG_NFC_ST21NFCA)`, `obj-$(CONFIG_NFC_ST_NCI)`, `obj-$(CONFIG_NFC_NXP_NCI)`, `obj-$(CONFIG_NFC_S3FWRN5)`, `obj-$(CONFIG_NFC_ST95HF)`, and `obj-$(CONFIG_NFC_VIRTUAL_NCI)`.

## Control Flow
There is no runtime flow. Kbuild evaluates the enabled config symbols and either descends into vendor directories or compiles single-object drivers such as `mei_phy.o`, `nfcsim.o`, `port100.o`, `trf7970a.o`, `st95hf.o`, and `virtual_ncidev.o`.

## Dependencies
The file relies on Kbuild conventions and on the matching Kconfig symbols defined in `drivers/nfc/Kconfig` and sourced child Kconfig files.

## Integration Points
It is the build bridge from top-level NFC configuration to implementation files. In this work item, it selects `fdp/`, `microread/`, `nfcmrvl/`, and `mei_phy.o` when their symbols are enabled.

## Risks
Symbol/object mismatches can silently omit a driver or compile a directory when its dependencies are not selected. Because transport modules live in subdirectories, the top-level Makefile must stay aligned with child Makefiles.

## Test/Build Signals
Build signal is straightforward: each enabled config should produce the expected object or module. `CONFIG_NFC_MEI_PHY=m` should build `mei_phy.ko`; directory-backed symbols should delegate to the corresponding child Makefile.
