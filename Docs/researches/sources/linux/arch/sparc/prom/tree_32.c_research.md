# Research: sources/linux/arch/sparc/prom/tree_32.c

## Purpose
Implements SPARC32 PROM device-tree traversal, property access, path lookup, and limited property mutation helpers.

## Important APIs/Data Structures
- Traversal and property APIs include `prom_getchild()`, `prom_getsibling()`, `prom_getproplen()`, `prom_getproperty()`, `prom_getint()`, `prom_getintdefault()`, `prom_getbool()`, `prom_getstring()`, `prom_searchsiblings()`, `prom_nextprop()`, `prom_finddevice()`, `prom_setprop()`, and `prom_inst2pkg()`.
- Uses the shared `promlib_buf` scratch buffer and PROM nodeops callbacks.

## Control Flow
- The helper routines lock around firmware operations, sanitize `-1` or null-like PROM return values, and present higher-level wrappers for integer, boolean, string, and path-based lookups.
- `prom_finddevice()` walks a slash-separated PROM path component by component through siblings and children.
- The file also exposes limited mutation with `prom_setprop()` and instance-to-package translation.

## Dependencies
- Depends on `prom_nodeops`, `prom_lock`, and `restore_current()` plus the SPARC32 PROM ABI.

## Integration Points
- This is the primary device-tree access layer for the SPARC32 PROM library and is used throughout early device and memory discovery.

## Risks
- Tree walking and property parsing both assume PROM node naming conventions and bounded scratch buffers.
- Because these calls cross into firmware under a global lock, misuse can affect both correctness and latency during early boot.

## Test/Build Signals
- Numerous `EXPORT_SYMBOL()` calls show this file is heavily reused.
- Runtime signals include successful root-node traversal, property retrieval, and path lookup from other PROM consumers.
