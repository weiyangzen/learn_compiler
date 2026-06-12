# Research: sources/linux/net/nfc/hci/Makefile

## Purpose
`hci/Makefile` defines the NFC HCI composite object and optional SHDLC link-layer object inclusion.

## Important APIs/data structures
- `obj-$(CONFIG_NFC_HCI) += hci.o` builds the HCI layer when enabled.
- `hci-y` links `core.o`, `hcp.o`, `command.o`, `llc.o`, and `llc_nop.o` into `hci.o`.
- `hci-$(CONFIG_NFC_SHDLC) += llc_shdlc.o` adds SHDLC support conditionally.

## Control flow
Kbuild composes `hci.o` from the always-required HCI files and conditionally appends SHDLC based on `CONFIG_NFC_SHDLC`.

## Dependencies
This file depends on `NFC_HCI` and `NFC_SHDLC` symbols from `hci/Kconfig`. Object names must correspond to files in `net/nfc/hci`.

## Integration points
The top-level NFC Makefile descends into `hci/` when `CONFIG_NFC_HCI` is enabled. HCI-based drivers link against the symbols produced by this composite object.

## Risks
Missing a required HCI component can break core HCI command, HCP, or LLC behavior. Optional SHDLC must only be linked when its Kconfig dependencies, including CRC support, are satisfied.

## Test/build signals
Build signals include successful `hci.o` linkage with core/HCP/command/LLC objects and conditional linkage of `llc_shdlc.o` under `CONFIG_NFC_SHDLC`.
