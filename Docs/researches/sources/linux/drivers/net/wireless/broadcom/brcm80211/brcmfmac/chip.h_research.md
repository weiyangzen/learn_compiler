# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.h

## Purpose
Declares the chip abstraction shared between brcmfmac bus drivers and `chip.c`. It exposes stable chip metadata, core descriptors, and bus callback contracts without exposing private core-list implementation details.

## Important APIs/data structures
`struct brcmf_chip` holds chip id, revision, enumeration base, chipcommon/PMU capabilities, RAM base/size, retention size, and printable name. `struct brcmf_core` identifies a discovered hardware core by id, revision, and register base. `struct brcmf_buscore_ops` is the required bus adapter for register reads/writes, bus preparation, reset/setup, and chip activation. Public functions cover attach/detach, core lookup, core state checks, core reset/disable, active/passive transitions, RAM info, save/restore capability, chip naming, and enum-base lookup.

## Control flow
Bus code constructs `brcmf_buscore_ops` and passes it to `brcmf_chip_attach`; callers then query metadata or manipulate cores through opaque `struct brcmf_chip` and `struct brcmf_core` handles. The header keeps control policy in `chip.c` while allowing bus-specific code to supply transport-specific MMIO behavior.

## Dependencies
Includes Linux integer types and indirectly depends on `struct chipcregs` via the `CORE_CC_REG` offset macro. Function declarations depend on Linux boolean and integer conventions used throughout the driver.

## Integration points
Used by SDIO/PCIe/USB low-level modules, firmware path selection, RAM download logic, and common preinit code that reports chip names.

## Risks
The callback contract is strict: missing or semantically wrong bus operations cause probe failure or hardware misprogramming. The closing comment references `BRCMF_AXIDMP_H`, which does not match the guard name and is a maintenance smell.

## Test/build signals
Compile-time users validate the prototypes. Probe-time success is visible through chip recognition, RAM information, and successful firmware activation on each supported bus.
