# Research: sources/linux/drivers/media/pci/mantis/mantis_dvb.h

## Purpose
`mantis_dvb.h` exposes the Mantis DVB integration API and small power-state enums used by board/frontend code.

## Important APIs/Data Structures
It defines `enum mantis_power` with `POWER_OFF` and `POWER_ON`, declares `mantis_frontend_power`, `mantis_frontend_soft_reset`, `mantis_dvb_init`, and `mantis_dvb_exit`, and exports the DVB adapter-number option symbol through `DVB_EXTERN_MOD_OPT_ADAPTER_NR`.

## Control Flow
The declared lifecycle is probe-time DVB init after DMA setup, board/frontend power and reset during frontend attachment/shutdown, and DVB exit before DMA/I2C/PCI teardown.

## Dependencies
The header depends on `struct mantis_pci` being available to C users and on DVB core module-option support.

## Integration Points
`mantis_cards.c` uses `mantis_dvb_init/exit`; board files call the frontend power/reset helpers before attaching demodulators and tuners.

## Risks
Power-state values are plain enum constants passed to GPIO-backed helpers; callers must use the correct board-specific GPIO config from `mantis_hwconfig`.

## Test/Build Signals
Compile-time signal is matching definitions in `mantis_dvb.c`. Runtime signal is frontends powering up during probe and powering down on module removal.
