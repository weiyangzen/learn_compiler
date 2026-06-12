# Research: sources/linux/drivers/uio/uio_fsl_elbc_gpcm.c

## Purpose
This file implements a UIO driver for peripherals connected to a Freescale enhanced Local Bus Controller in GPCM mode. It configures an eLBC bank from device tree, exposes the chip-select memory window, and optionally supplies type-specific interrupt handling for Hilscher netX 51/52 devices.

## Important APIs and Data Structures
`struct fsl_elbc_gpcm` stores the device, local bus register base, bank number, peripheral name, and optional init/shutdown/IRQ callbacks. Sysfs attributes `reg_br` and `reg_or` allow constrained runtime viewing/updating of bank BR/OR registers. Key functions include `get_of_data()`, `check_of_data()`, `uio_fsl_elbc_gpcm_probe()`, `uio_fsl_elbc_gpcm_remove()`, and optional `netx5152_*` helpers.

## Control Flow
Probe verifies the global eLBC controller, parses the child node resource, bank, BR/OR values, optional type, IRQ, and UIO name, validates the resource against the requested bank configuration, warns if changing an already valid bank, writes OR then BR, maps the chip window, fills `struct uio_info`, runs type init, registers UIO, and stores driver data. Remove unregisters UIO, runs type shutdown, and unmaps the window.

## Dependencies
The driver depends on OF address/IRQ parsing, Freescale local bus controller globals and register definitions, UIO core, platform driver infrastructure, and optional `CONFIG_UIO_FSL_ELBC_GPCM_NETX5152`.

## Integration Points
It binds `fsl,elbc-gpcm-uio` device tree nodes. UIO exposes the chip window to userspace, while driver-specific sysfs attributes expose local bus BR/OR state. Optional netX support disables/enables device interrupts around UIO events.

## Risks
The driver programs shared local-bus bank registers; incorrect DT BR/OR values can affect other peripherals or address decoding. Sysfs writes intentionally permit only constrained changes, but still modify live bus timing/behavior. Optional IRQs are ignored unless a type-specific handler exists. The global `fsl_lbc_ctrl_dev` must already be initialized.

## Test and Build Signals
Build requires `CONFIG_UIO_FSL_ELBC_GPCM`, Freescale LBC support, OF, and UIO core. Runtime signals include validation of bank/address/mask, `/dev/uioX` with one physical map, working `reg_br`/`reg_or` sysfs files, optional netX interrupt events, and clean shutdown disabling netX interrupts.
