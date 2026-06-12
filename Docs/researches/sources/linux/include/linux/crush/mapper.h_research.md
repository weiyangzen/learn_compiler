# Research: sources/linux/include/linux/crush/mapper.h

## Purpose
This header declares the CRUSH mapping entry points that locate rules, execute placement rules, and size/init per-map workspaces.

## Important APIs/data structures
APIs include `crush_find_rule()`, `crush_do_rule()`, `crush_work_size()`, and `crush_init_workspace()`. The functions operate on `struct crush_map`, output arrays, weight arrays, and optional choose arguments.

## Control flow
Callers find a rule by ruleset/type/size, allocate workspace sized by `crush_work_size()`, initialize it, and call `crush_do_rule()` to fill placement results for an input object value.

## Dependencies
It includes `crush.h` for map and workspace types.

## Integration points
This file is the direct interface between Ceph object placement callers and the CRUSH map/rule engine.

## Risks
Output buffer sizing, workspace sizing, and rule selection must be correct. Bad choose args or weights can affect placement or return invalid results. Placement determinism means behavioral changes can move data.

## Test/build signals
Known CRUSH mapping vectors, workspace size checks, invalid rule handling, and Ceph client tests are the relevant signals.
