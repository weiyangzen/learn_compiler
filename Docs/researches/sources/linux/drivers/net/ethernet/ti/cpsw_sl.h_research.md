# Research: sources/linux/drivers/net/ethernet/ti/cpsw_sl.h

## Purpose
`cpsw_sl.h` is the public header for the CPSW sliver/CPGMAC_SL helper library. It defines abstract sliver register IDs, MACCONTROL function bits, the opaque `struct cpsw_sl`, and exported helper prototypes.

## Important APIs/Data Structures
- `enum cpsw_sl_regs` names abstract sliver registers such as `CPSW_SL_MACCONTROL`, `CPSW_SL_MACSTATUS`, `CPSW_SL_SOFT_RESET`, `CPSW_SL_RX_MAXLEN`, and `CPSW_SL_RX_PRI_MAP`.
- The anonymous enum of `CPSW_SL_CTL_*` values defines MACCONTROL capabilities, including duplex, loopback, flow control, GMII/GIG/XGIG, command idle, interface control, short-gap, CRC type, XGMII, and copy-frame modes.
- `struct cpsw_sl` is opaque to callers; implementation details stay in `cpsw_sl.c`.
- Prototypes expose create/get, reset, control set/clear/reset, idle wait, and abstract register read/write APIs.

## Control Flow
- This header has no executable flow.
- Callers obtain a sliver object with `cpsw_sl_get`, then use register and control helpers during slave open, link changes, link-down cleanup, and reset paths.

## Dependencies
- Includes `<linux/device.h>` for `struct device`.
- Uses kernel integer and MMIO types expected through normal kernel includes.
- Implemented by `cpsw_sl.c` and consumed by the CPSW front-end and shared runtime files.

## Integration Points
- `cpsw_priv.h` stores `struct cpsw_sl *mac_sl` inside each `struct cpsw_slave`.
- `cpsw.c` and `cpsw_new.c` use `CPSW_SL_CTL_*` bits when translating PHY link state into MACCONTROL programming.
- `cpsw_priv.c` and front-end open paths use the register enum to set RX priority maps and max RX lengths.

## Risks
- The control-bit enum reflects hardware bit positions; changing values breaks MACCONTROL programming.
- New abstract register IDs require updating every register map in `cpsw_sl.c`.
- Because `cpsw_sl` is opaque, all direct sliver access must go through APIs that validate per-SoC support.

## Test/Build Signals
- Compile checks should ensure every enum register has a corresponding map entry in each supported device map.
- Runtime coverage should verify `cpsw_sl_ctl_set/clr` accept only supported feature bits for a selected device ID.
- Link-mode tests should confirm the expected MACCONTROL bits are set for speed, duplex, pause, and interface mode.
