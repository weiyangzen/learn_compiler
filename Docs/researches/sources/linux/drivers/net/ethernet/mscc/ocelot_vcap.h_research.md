# Research: sources/linux/drivers/net/ethernet/mscc/ocelot_vcap.h

## Purpose

`ocelot_vcap.h` is the local header for Ocelot VCAP support. It exposes the VCAP initialization/statistics entry points used inside the MSCC driver and declares the TC flower setup hook that converts Linux flow offloads into Ocelot VCAP rules.

## Important APIs/data structures

- `OCELOT_POLICER_DISCARD` defines the reserved policer index used to drop CPU-directed traffic.
- `ocelot_vcap_filter_stats_update()` reads and clears packet counters for a VCAP filter.
- `ocelot_vcap_init()` initializes VCAP blocks and shared VCAP policer state.
- `ocelot_setup_tc_cls_flower()` is the classifier offload entry point for flower rules.
- The header depends on `struct ocelot`, `struct ocelot_vcap_filter`, `struct ocelot_port_private`, and `struct flow_cls_offload`.

## Control flow

- This file contains declarations only; control flow is in `ocelot_vcap.c` and the flower offload source.
- Consumers include the header to call VCAP initialization during switch probe and statistics updates or flower setup during TC offload operations.

## Dependencies

- Includes local `"ocelot.h"` for driver-private state.
- Includes `<soc/mscc/ocelot_vcap.h>` for public VCAP filter/action/key definitions.
- Includes `<net/flow_offload.h>` for the TC flower offload structure.

## Integration points

- Bridges the local MSCC Ethernet driver with the shared Ocelot VCAP definitions under `soc/mscc`.
- Used by the platform Ocelot switch driver during initialization and by TC/classifier offload handling.
- The discard policer constant must match the policer range configured by the platform driver.

## Risks

- Any prototype drift from the C implementations will fail the build or hide missing symbol changes.
- `OCELOT_POLICER_DISCARD` is a hardware index; changing it without checking platform policer ranges could conflict with user policers.
- The header exposes only a narrow subset of VCAP functions, so callers needing add/delete APIs rely on shared public headers instead.

## Test/build signals

- Header validation is primarily compile-time: users of the prototypes should build without implicit declarations or type mismatches.
- Runtime signals come from successful Ocelot probe, TC flower rule installation, and filter statistics queries.
