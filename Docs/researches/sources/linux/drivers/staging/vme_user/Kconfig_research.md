# Research: sources/linux/drivers/staging/vme_user/Kconfig

## Purpose
This Kconfig file defines configuration options for the staging VME bus framework, bridge drivers, fake bridge, and user-space access driver. It controls whether VME support and related modules are visible and buildable.

## Important APIs/Data Structures
The primary symbol is `menuconfig VME_BUS`, a boolean depending on `PCI`. Under it are `config VME_TSI148`, `config VME_FAKE`, and `config VME_USER`, all tristate options with help text. `VME_TSI148` additionally depends on `HAS_DMA`.

## Control Flow
Kconfig first gates the submenu on `VME_BUS`. If enabled, bridge-driver and device-driver options become visible. Selected tristate values drive the VME Makefile's conditional object list.

## Dependencies
The VME framework depends on PCI. The TSI148 bridge depends on DMA capability. The fake bridge and user-space driver are gated only by `VME_BUS` in this file.

## Integration Points
`VME_BUS` builds `vme.o`, `VME_USER` builds `vme_user.o`, `VME_TSI148` builds `vme_tsi148.o`, and `VME_FAKE` builds `vme_fake.o` through the listed Makefile. The options organize bridge and device drivers under one staging menu.

## Risks
Because `VME_BUS` is boolean while child drivers are tristate, module/built-in combinations depend on normal Kbuild handling and may expose link ordering issues if source dependencies are not correctly expressed. The user-space driver advertises compatibility with an older external interface, so ABI expectations can be a maintenance risk.

## Test/Build Signals
Configuration tests should verify visibility under `PCI`, hidden state without `VME_BUS`, and `HAS_DMA` gating for TSI148. Build tests should cover built-in and module combinations for fake, TSI148, and user-space VME drivers.
