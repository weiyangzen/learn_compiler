# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_main.h

## Purpose

This header defines the DSAF core data model and public API for HNS. It contains DSAF mode constants, queue/table sizing, hardware table structures, interrupt-stat structures, misc-operation callbacks, the central `struct dsaf_device`, private TCAM mirror types, inline TCAM register helpers, and function prototypes used by MAC and AE adapter code.

## Important APIs/Data Structures

- `enum dsaf_mode`, `enum hal_dsaf_mode`, and `enum hal_dsaf_tc_mode` describe DSAF operating modes and hardware enable/traffic-class settings.
- `struct dsaf_tbl_tcam_data`, `struct dsaf_tbl_tcam_mcast_cfg`, `struct dsaf_tbl_tcam_ucast_cfg`, and `struct dsaf_tbl_line_cfg` model hardware MAC table payloads.
- `struct dsaf_drv_mac_single_dest_entry` and `struct dsaf_drv_mac_multi_dest_entry` are software inputs for unicast and multicast table operations.
- `struct dsaf_hw_stats` records per-node DSAF counters.
- `struct hnae_vf_cb` embeds an HNAE handle and ties it to DSAF, MAC, and port index state.
- `struct dsaf_misc_op` abstracts platform-specific reset, LED, SFP, PHY-interface, and serdes-loopback operations.
- `struct dsaf_device` is the central DSAF object: device, HNAE AE, mapped bases, regmap, descriptor/buffer settings, mode/version, RCB/PPE/MAC children, misc ops, stats, interrupt stats, and TCAM lock.
- Public prototypes expose MAC table, AE, stats, register, promisc, pause, and drain operations.

## Control Flow

- `hns_dsaf_main.c` allocates `struct dsaf_device`, fills configuration fields, initializes DSAF hardware, and attaches MAC/PPE/RCB state.
- MAC table writers use the inline TCAM address and pulse helpers before programming hardware entries.
- The AE adapter uses `hns_ae_get_vf_cb()` to recover DSAF-specific state from a generic `struct hnae_handle`.
- Private data is appended after `struct dsaf_device`; `hns_dsaf_dev_priv()` returns that trailing storage for `struct dsaf_drv_priv`.

## Dependencies

- Includes `hnae.h`, `hns_dsaf_reg.h`, and `hns_dsaf_mac.h`, coupling the DSAF core to HNAE types, register constants, and MAC control types.
- Depends on DSAF sizing constants from the register/header layer, such as queue, port, channel, TCAM, and node counts.
- Public function prototypes are implemented primarily by `hns_dsaf_main.c` and `hns_ae_adapt.c`.

## Integration Points

- `hns_dsaf_mac.c` consumes table, pause, promisc, drain, and mode-fix APIs from this header.
- `hns_ae_adapt.c` consumes `struct hnae_vf_cb`, AE init/uninit prototypes, and stats/register APIs.
- `hns_dsaf_misc.c` fills `struct dsaf_misc_op` instances returned to the DSAF device.
- GMAC/XGMAC backends reach DSAF state through `struct hns_mac_cb` and `struct dsaf_device` definitions.

## Risks

- Several structures mirror hardware register layouts or bit masks; field size changes could break TCAM programming.
- `hns_dsaf_dev_priv()` assumes private storage is allocated immediately after `struct dsaf_device`.
- `struct dsaf_misc_op` callbacks are required by multiple runtime paths; a partially filled table would cause NULL function calls.
- Header inclusion between DSAF and MAC headers is tightly coupled and can be fragile during refactoring.
- `DSAF_PORT_MSK_NUM` depends on total queue and service-port counts; changes to queue topology affect multicast mask sizing.

## Test/Build Signals

- Build signal: all listed HNS files must agree on `struct dsaf_device`, `struct hnae_vf_cb`, and table API prototypes.
- Layout signal: flexible/private allocation in `hns_dsaf_alloc_dev()` must provide enough trailing storage for `struct dsaf_drv_priv`.
- Diagnostic signal: DSAF stats and register-dump functions use constants defined here for expected counts.
- Address signal: UC/MC table APIs should receive correctly populated `struct dsaf_drv_mac_single_dest_entry` values from the MAC layer.
