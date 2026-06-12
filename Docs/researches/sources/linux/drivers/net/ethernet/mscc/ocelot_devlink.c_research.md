# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_devlink.c

## Purpose

This file implements devlink shared-buffer support for the Ocelot switch core. It translates Linux devlink-sb pools, per-port pool thresholds, per-TC bindings, and occupancy queries into Ocelot queue-system resource watermarks. The modeled hardware resources are packet buffer memory and frame references, each tracked for ingress and egress.

## Important APIs/Data Structures

- Watermark index macros map the four hardware resource banks into per-port, per-priority, and per-drop-precedence entries: `BUF_Q_RSRV_I/E`, `BUF_P_RSRV_I/E`, `REF_Q_RSRV_I/E`, `REF_P_RSRV_I/E`, `BUF_COL_SHR_I/E`, and `REF_COL_SHR_I/E`.
- `ocelot_wm_read()`, `ocelot_wm_write()`, and `ocelot_wm_status()` access `QSYS_RES_CFG` and `QSYS_RES_STAT` through Ocelot register helpers and chip-specific watermark encode/decode/stat callbacks.
- `ocelot_sb_pool_get/set()`, `ocelot_sb_port_pool_get/set()`, `ocelot_sb_tc_pool_bind_get/set()`, and occupancy helpers are the devlink-facing exported APIs used by `ocelot_net.c`.
- `ocelot_sb_pool[]` describes devlink pool metadata and cell sizes for buffer cells versus frame references.

## Control Flow

`ocelot_devlink_sb_register()` registers two shared buffers with devlink, initializes pool sizes from `packet_buffer_size` and `num_frame_refs`, then calls `ocelot_watermark_init()`. Initialization sets all TCs into resource QoS mode, clears all reservation watermarks, disables per-TC sharing watermarks, and lets drop-precedence 0 sharing consume the unreserved pool remainder.

Setter APIs save the previous pool or threshold value, apply the new setting, run `ocelot_watermark_validate()`, and roll back on overcommit. Successful changes recompute sharing watermarks so configured reservations and total pool sizes remain consistent. Occupancy snapshots are intentionally a stub because the hardware lacks an atomic snapshot mechanism; max-clear reads the clear-on-read counters.

## Dependencies

This file depends on `ocelot.h`, devlink shared-buffer types, Ocelot queue-system registers, `ocelot->ops->wm_enc`, `wm_dec`, and `wm_stat`, plus shared constants such as `OCELOT_NUM_TC`, `OCELOT_BUFFER_CELL_SZ`, `OCELOT_SB_BUF`, and `OCELOT_SB_REF`.

## Integration Points

`ocelot_net.c` wires these functions into `struct devlink_ops`. Silicon-specific drivers provide the watermark callbacks. Devlink users configure these through standard `devlink sb` operations, while the Ocelot core keeps the actual hardware sharing registers synchronized.

## Risks

The pool index naming is easy to misread because `ocelot_sb_pool_get()` maps nonzero pool index to ingress and zero to egress. All validation assumes the sum of reservations can be read accurately from hardware. Underflow in sharing calculations is prevented by validation, so future direct register writes outside this file could break assumptions. Occupancy reads are not atomic and max-use values clear on read.

## Test/Build Signals

Build coverage comes from compiling the Ocelot switch library with devlink enabled. Runtime signals include successful devlink SB registration, `devlink sb pool show/set`, port-pool and tc-bind threshold changes, rejection of oversized reservations with extack messages, and plausible occupancy values after traffic.
