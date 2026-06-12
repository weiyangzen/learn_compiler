# Research: sources/linux/drivers/net/ethernet/mscc/vsc7514_regs.c

## Purpose

`vsc7514_regs.c` provides the VSC7514-specific register maps, regfield definitions, and VCAP key/action field layouts consumed by the generic Ocelot switch driver. It is data-heavy glue between symbolic Ocelot register IDs and the VSC7514 memory layout.

## Important APIs/data structures

- `vsc7514_regfields[REGFIELD_MAX]` maps logical regfield IDs to bit ranges, including replicated per-port fields.
- Target register arrays map ANA, QS, QSYS, REW, SYS, VCAP, PTP, and DEV_GMII register IDs to offsets.
- `vsc7514_regmap[TARGET_MAX]` exports target-to-regmap-array lookup for Ocelot register accessors.
- VCAP field arrays define ES0 keys/actions, IS1 keys/actions, and IS2 keys/actions using `struct vcap_field`.
- `vsc7514_vcap_props[]` describes each VCAP block target, action type width, action table widths/counts, and key/action field arrays.

## Control flow

- There is no runtime logic beyond static table initialization and exported symbols.
- During Ocelot probe, `ocelot_chip_init()` passes `vsc7514_regfields` into regfield initialization and assigns `vsc7514_regmap`.
- VCAP initialization and rule programming later read `vsc7514_vcap_props` to calculate field offsets and action layouts.

## Dependencies

- Includes `<soc/mscc/ocelot_vcap.h>` and `<soc/mscc/vsc7514_regs.h>` for symbolic field/register IDs.
- Includes local `"ocelot.h"` for target and regmap declarations.
- Depends on register IDs and enum values staying synchronized with the Ocelot core and generated/register-header definitions.

## Integration points

- Exported `vsc7514_regfields`, `vsc7514_regmap`, and `vsc7514_vcap_props` are consumed by `ocelot_vsc7514.c` and the Ocelot VCAP implementation.
- ANA/QSYS/SYS/REW tables support switching, learning, QoS, statistics, pause, PTP, and port-mode operations across the Ocelot core.
- VCAP tables are the authoritative offsets used by TC flower offload and internal trap/filter rules.

## Risks

- Any incorrect offset or bit range produces silent hardware misprogramming rather than a normal C failure.
- Duplicated table entries in the local source, such as repeated REW/ES0 action entries, are maintenance hazards and should be checked against the hardware manual.
- VCAP action width/count values must match the hardware constants detected at runtime; mismatches corrupt packed actions.
- Replicated regfield counts assume 12 ports and 4-byte spacing, so using this table on a different derivative would be unsafe.

## Test/build signals

- Compile/link signals are successful exports and consumers resolving `vsc7514_regmap`, `vsc7514_regfields`, and `vsc7514_vcap_props`.
- Runtime probe should successfully initialize regfields and detect VCAP constants without warnings.
- Functional signals include correct port statistics, VLAN/QoS/register operations, PTP register access, and TC flower rules matching as programmed.
