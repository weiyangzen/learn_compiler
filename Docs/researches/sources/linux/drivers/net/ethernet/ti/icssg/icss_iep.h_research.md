# Research: sources/linux/drivers/net/ethernet/ti/icssg/icss_iep.h

## Purpose

`icss_iep.h` defines the public ICSS IEP timer interface for TI ICSSG Ethernet and related clients. It names logical registers, describes platform layout data, exposes the `struct icss_iep` state and firmware clock operation hooks, and declares lifecycle/accessor APIs implemented by `icss_iep.c`.

## Important APIs/Data Structures

- The top-level enum assigns logical indices for global config/status, compensation, counter, capture, compare, sync, and max-register values used by regmap offset tables.
- `struct icss_iep_plat_data` holds a regmap config, per-register offsets, and feature flags for SoC variants.
- `struct icss_iep` contains device/MMIO/regmap state, client ownership, reference clock information, PTP clock info, compensation settings, firmware ops, perout/PPS state, compare IRQ, latch enable mask, and work item.
- `struct icss_iep_clockops` is the firmware-specific callback contract for time set/adjust/get, perout enable, and external timestamp enable.
- Public functions cover acquisition by phandle/index, release, PHC initialization/exit, counter accessors, PHC index query, and firmware-only init/exit.

## Control Flow

- A client calls `icss_iep_get()` or `icss_iep_get_idx()` using its DT node, then either initializes PHC support with `icss_iep_init()` or starts raw firmware timebase mode with `icss_iep_init_fw()`.
- Clients later call `icss_iep_exit()` or `icss_iep_exit_fw()` and release ownership with `icss_iep_put()`.
- Counter read helpers allow other ICSSG code to read low/high counter words without registering a PHC.

## Dependencies

- Linux mutex, PTP clock kernel, and regmap headers.
- Implementation-specific feature flags and register offsets are provided in `icss_iep.c`.
- `prueth_iep_clockops` is declared extern for ICSSG Ethernet firmware integration.

## Integration Points

- ICSSG Ethernet driver structures use this header to manage a PHC and timestamp conversions.
- Firmware-specific clockops let PRU firmware coordinate timestamping while still exposing a standard Linux PTP clock.
- DT `ti,iep` phandles are the acquisition mechanism used by clients.

## Risks

- `struct icss_iep` is exposed in the header, so external code can depend on internal fields and weaken encapsulation.
- The header declares feature state such as `pps_enabled`, `perout_enabled`, and `latch_enable`; consistency depends on implementation locking in `icss_iep.c`.
- Clients must pair `icss_iep_get*()` with `icss_iep_put()` to avoid leaked device references and blocked ownership for later clients.

## Test/Build Signals

- Build coverage comes from both `icss_iep.c` and ICSSG Ethernet clients including the header.
- Runtime signals include successful phandle acquisition, PHC init/exit, firmware-only init/exit, and correct high/low counter reads on 32-bit and 64-bit IEP variants.
