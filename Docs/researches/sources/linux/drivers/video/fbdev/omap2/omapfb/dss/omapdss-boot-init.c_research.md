# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/omapdss-boot-init.c

## Purpose
This early init file rewrites connected display/panel/encoder device-tree compatible strings by prepending `omapdss,`. It exists to bind OMAPDSS-specific panel drivers while DT data remains in a more generic form.

## Important APIs/data structures
The file has one init entry point, `omapdss_boot_init()`, registered with `subsys_initcall()`. Internal state uses `struct dss_conv_node` entries on `dss_conv_list` to track nodes discovered through graph walking and whether a node is a root that should not be rewritten. Helper functions count compatible strings, allocate replacement properties, prefix each string, walk remote graph endpoints, and avoid duplicate nodes.

## Control flow
At subsystem init, the code finds an enabled DSS root node matching TI OMAP/DRA DSS compatibles. It walks the DSS graph starting at the root and also walks each available child with a compatible property as a root. Graph walking adds nodes to the list, follows endpoint remote port parents if available/enabled, and avoids nodes already listed. Finally it drains the list: non-root nodes are "omapified" by allocating a new compatible string array with `omapdss,` prepended to each string, updating the property, dropping node references, and freeing list entries.

## Dependencies
The file depends on Linux OF and OF graph APIs plus early init memory allocation. It is independent from the rest of the DSS runtime code except for compatible-string conventions.

## Integration points
The rewritten compatible strings influence later platform-driver matching for OMAPDSS-specific panel and encoder drivers. The graph traversal starts from DSS-compatible root nodes and connected children/endpoints in the live device tree.

## Risks
This mutates the live device tree during boot, which is inherently transitional and can surprise generic driver matching. Allocation failures are silently ignored for property updates or list entries. `omapdss_omapify_node()` checks only the first compatible string for an existing prefix. If graph traversal misses a connected node, that node will not be rewritten and may fail to bind to OMAPDSS-specific drivers.

## Test/build signals
Build requires OF graph support. Runtime signals include prefixed compatible strings for non-root connected nodes before panel/encoder driver matching, no duplicate traversal loops, and no changes when no enabled DSS root exists. Failures usually surface later as panel/encoder probe mismatches rather than direct errors from this file.
