# Research: sources/linux/drivers/media/pci/ddbridge/ddbridge-max.c

## Purpose
`ddbridge-max.c` implements MAX card frontend support, especially LNB control, DiSEqC handling, frontend emulation modes, MxL5xx attachment, and MCI/SX8 attachment glue.

## Important APIs/Data Structures
Exported APIs are `ddb_lnb_init_fmode`, `ddb_fe_attach_mxl5xx`, and `ddb_fe_attach_mci`. Important state is stored in `struct ddb_link.lnb` and per-port `struct ddb_dvb` fields such as `set_input`, `tone`, `voltage`, `diseqc_send_master_cmd`, and `input`. Module parameters are `fmode`, `fmode_sat`, and `old_quattro`.

## Control Flow
LNB helper functions write `LNB_CONTROL`, `LNB_BUF_LEVEL`, and `LNB_BUF_WRITE` registers, waiting for `LNB_BUSY` to clear. SEC operations are wrapped so DVB frontend tone, voltage, and DiSEqC requests update shared LNB state, optionally translate quattro-style satellite band/polarization to tuner input selection, and call original frontend callbacks when needed. `ddb_fe_attach_mxl5xx` attaches MxL5xx through I2C, initializes per-input LNBs, sets fmode, and overrides DVB SEC ops. `ddb_fe_attach_mci` selects `ddb_max_sx8_cfg`, attaches via `ddb_mci_attach`, initializes LNBs, and installs the same SEC wrappers.

## Dependencies
This file depends on DDBridge core structures, register constants, MMIO helpers, MCI support, `ddbridge-max.h`, and the `mxl5xx` frontend. It also reads MxL firmware from flash through `ddbridge_flashread`.

## Integration Points
`ddbridge-core.c` calls the attach functions for `DDB_TUNER_MXL5XX` and `DDB_TUNER_MCI_SX8` port types. Sysfs `fmodeN` in core calls `ddb_lnb_init_fmode`. `ddbridge-sx8.c` supplies the MCI config for SX8.

## Risks
LNB state is shared between multiple logical inputs and must remain protected by `link->lnb.lock`. Fmode translation changes tuner input behavior based on voltage/tone, so regressions can break satellite band selection. `lnb_set_voltage` has cached old-voltage behavior and voltage bitmaps that must match hardware semantics. Firmware flash read address and MxL config are hardware-specific.

## Test/Build Signals
Build requires the MAX, MCI, and MxL5xx pieces. Runtime signals include successful MxL5xx or MCI frontend attachment, no `No ... function pointer` errors, LNB init commands completing without busy warnings, DiSEqC writes reaching hardware, and `fmode` sysfs updates changing link state.
