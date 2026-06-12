# Research: sources/linux/drivers/net/ethernet/ti/cpsw_sl.c

## Purpose
`cpsw_sl.c` implements the CPSW sliver/CPGMAC_SL register helper library. It abstracts SoC-specific sliver register maps and supported MACCONTROL bits, then exposes register read/write, soft reset, MACCONTROL set/clear/reset, and idle-wait operations for CPSW slave-port MACs.

## Important APIs/Data Structures
- Register maps `cpsw_sl_reg_map_cpsw`, `cpsw_sl_reg_map_66ak2hk`, `cpsw_sl_reg_map_66ak2x_xgbe`, and `cpsw_sl_reg_map_66ak2elg_am65` translate `enum cpsw_sl_regs` to hardware offsets.
- `CPSW_SL_REG_NOTUSED` marks unsupported registers in a map.
- `struct cpsw_sl` stores device, adjusted sliver base, selected register map, supported control feature mask, and idle status mask.
- `struct cpsw_sl_dev_id` maps device IDs to register maps, base offsets, supported MACCONTROL features, and idle masks.
- Exported APIs: `cpsw_sl_get`, `cpsw_sl_reg_read`, `cpsw_sl_reg_write`, `cpsw_sl_reset`, `cpsw_sl_ctl_set`, `cpsw_sl_ctl_clr`, `cpsw_sl_ctl_reset`, and `cpsw_sl_wait_for_idle`.

## Control Flow
- `cpsw_sl_get` allocates a sliver object, matches `device_id`, stores the map/features/idle mask, applies any register-base offset, and returns the object.
- Read/write helpers reject unsupported register IDs, log the access, and perform MMIO reads/writes.
- `cpsw_sl_reset` sets the sliver soft-reset bit, polls until it clears or timeout expires, and logs an error on timeout.
- `cpsw_sl_ctl_set/clr` validate requested bits against `control_features`, then read-modify-write MACCONTROL.
- `cpsw_sl_wait_for_idle` polls MACSTATUS until the SoC-specific idle mask is present.

## Dependencies
- Uses Linux MMIO, delay, device logging, allocation, and bit helpers.
- Public constants and prototypes come from `cpsw_sl.h`.
- Consumers in `cpsw.c`, `cpsw_new.c`, and `cpsw_priv.c` use this layer for link-speed, duplex, pause, reset, RX max length, and priority map programming.

## Integration Points
- `cpsw_init_common` creates a `cpsw_sl` object for each slave using `cpsw_sl_get("cpsw", ...)`.
- Slave open paths reset slivers, clear MACCONTROL, program RX priority mapping and RX max length, then link-adjust paths set GMII/GIG/FULLDUPLEX/pause/interface bits.
- Link-down paths wait for idle and reset MACCONTROL before disabling forwarding.
- Shared timestamp and queue setup code uses slave registers outside this sliver enum through `slave_read/write`, so this file covers only CPGMAC_SL submodule registers.

## Risks
- Passing the wrong `device_id` selects an incompatible register map or feature mask.
- Unsupported register reads return 0 after logging, which could be mistaken for a valid hardware value by callers.
- `cpsw_sl_ctl_set/clr` return `u32` despite returning negative errno on validation failure; callers that ignore the return lose error information.
- Timeout polling uses caller-provided millisecond timeout; too-short values can log false reset/idle failures on slow hardware.

## Test/Build Signals
- Build all consumers and verify exported GPL symbols resolve.
- Runtime tests should cover reset, link up/down MACCONTROL transitions for 10/100/1000 modes, pause enable bits, RX max length programming, and idle waits.
- Hardware variants with different maps should be tested because `CPSW_SL_REG_NOTUSED`, base offsets, and K3 idle masks differ.
