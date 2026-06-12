# Research: sources/linux/arch/sparc/prom/tree_64.c

## Purpose
Provides the SPARC64 IEEE-1275 device-tree access layer, covering node traversal, property access, property iteration, path lookup, and handle-to-path translation.

## Important APIs/Data Structures
- Key helpers include `prom_getchild()`, `prom_getparent()`, `prom_getsibling()`, `prom_getproplen()`, `prom_getproperty()`, `prom_getint()`, `prom_getintdefault()`, `prom_getbool()`, `prom_getstring()`, `prom_nodematch()`, `prom_searchsiblings()`, `prom_firstprop()`, `prom_finddevice()`, `prom_node_has_property()`, `prom_inst2pkg()`, and `prom_ihandle2path()`.
- Uses the common `prom_node_to_node()` helper and the direct command path.

## Control Flow
- Most routines build small p1275 argument arrays and dispatch them through `p1275_cmd_direct()`, then normalize `-1` or empty results.
- Path search and sibling search layer more convenient lookup logic on top of the raw node and property calls.
- Property iteration starts with `prom_firstprop()` and then walks forward using the firmware `nextprop` service.

## Dependencies
- Depends on the p1275 command transport and PROM naming constants such as `prom_peer_name` and `prom_getprop_name`.

## Integration Points
- Supplies the foundational device-tree API for SPARC64 early boot and firmware-facing subsystems.

## Risks
- This layer is small but pervasive; a wrong command layout or return-value normalization bug would contaminate many unrelated early-boot users.
- Firmware path and property strings are trusted enough that buffer sizing and termination still matter.

## Test/Build Signals
- Heavy symbol export indicates wide reuse.
- Runtime signals are correct device-tree traversal, property iteration, and handle-to-path conversions during boot and firmware interactions.
