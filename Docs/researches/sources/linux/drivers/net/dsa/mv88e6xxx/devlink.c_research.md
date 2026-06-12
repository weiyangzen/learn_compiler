# Research: sources/linux/drivers/net/dsa/mv88e6xxx/devlink.c

## Purpose
`devlink.c` exposes mv88e6xxx switch internals through DSA devlink: runtime ATU hash configuration, ATU resource sizing/occupancy, register/table snapshots, and ASIC identification. It is a diagnostics and management layer over Global1, Global2, and per-port register helpers.

## Important APIs/data structures
Important entry points are `mv88e6xxx_setup_devlink_params()`, `mv88e6xxx_devlink_param_get()`, `mv88e6xxx_devlink_param_set()`, `mv88e6xxx_setup_devlink_resources()`, `mv88e6xxx_setup_devlink_regions_global()`, `mv88e6xxx_setup_devlink_regions_port()`, teardown counterparts, and `mv88e6xxx_devlink_info_get()`. Internal snapshot formats include `mv88e6xxx_devlink_atu_entry`, `mv88e6xxx_devlink_vtu_entry`, `mv88e6xxx_devlink_stu_entry`, `mv88e6xxx_region_priv`, and `mv88e6xxx_region`.

## Control flow
Parameter get/set locks the register bus, dispatches by devlink parameter id, and calls chip ops for ATU hash support. Resource setup registers an ATU parent and four ATU bin children, then hooks occupancy callbacks that program Global2 ATU stats, trigger a Global1 ATU get-next, and read occupancy. Region setup iterates `mv88e6xxx_regions`, applies optional feature predicates, calculates dynamic sizes for ATU/VTU/STU, and creates devlink regions. Snapshot callbacks allocate a table, lock registers, dump Global1/Global2/port registers or iterate ATU/VTU/STU/PVT hardware tables, then return the buffer to devlink with `kfree` as destructor.

## Dependencies
This file depends on DSA devlink helpers, `chip->info->ops`, `mv88e6xxx_reg_lock()`, Global1 ATU/VTU/STU helpers, Global2 ATU stats/PVT helpers, and per-port register access from `port.h`. It also depends on feature helpers such as `mv88e6xxx_has_stu()`, `mv88e6xxx_has_pvt()`, and size helpers such as `mv88e6xxx_num_macs()`.

## Integration points
The file is integrated from the switch setup/teardown path through functions declared in `devlink.h`. Devlink users see the `ATU_hash` runtime parameter, `ATU` resource hierarchy, global regions named `global1`, `global2`, `atu`, `vtu`, `stu`, `pvt`, and per-port `port` regions. The info callback reports `DEVLINK_INFO_VERSION_GENERIC_ASIC_ID` from `chip->info->name`.

## Risks
Snapshot sizes are conservative superset formats, so consumers must parse by chip generation. Snapshot iteration depends on hardware get-next semantics and on `chip->fid_bitmap`; stale FID tracking can omit ATU rows. Error paths free partial buffers, but `mv88e6xxx_setup_devlink_regions_global()` only destroys regions below the failing index and assumes null/valid `chip->regions` state. ATU occupancy callbacks log failures but return zero occupancy, which can hide hardware access errors from devlink resource display.

## Test/build signals
Build coverage requires DSA, devlink, and mv88e6xxx symbols. Runtime signals include successful devlink parameter registration, visible devlink resources/regions, snapshot creation without MDIO errors, and correct `devlink info` ASIC id. Useful fault tests are unsupported ATU hash ops returning `-EOPNOTSUPP`, injected register read failures during snapshots, and devices without STU/PVT skipping those regions.
