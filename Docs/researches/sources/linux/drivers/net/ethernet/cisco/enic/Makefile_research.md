# Research: sources/linux/drivers/net/ethernet/cisco/enic/Makefile

## Purpose
This Makefile defines the object composition of the Cisco enic driver.

## Important APIs/data structures
`obj-$(CONFIG_ENIC) := enic.o` declares one final kbuild target. `enic-y` lists the component objects: `enic_main.o`, vNIC queue/interrupt/device/resource objects, `enic_dev.o`, `enic_pp.o`, `enic_ethtool.o`, `enic_api.o`, `enic_clsf.o`, `enic_rq.o`, and `enic_wq.o`.

## Control flow
When `CONFIG_ENIC` is enabled, kbuild compiles each `enic-y` object and links them into `enic.o`, then either into the kernel or the `enic.ko` module depending on tristate value.

## Dependencies
This file depends on `CONFIG_ENIC` from Kconfig and on all listed source files being present. Several listed files are outside this work item, but their names show integration with the files researched here.

## Integration points
The Makefile ties public helper modules such as `enic_dev.c`, `enic_api.c`, `enic_clsf.c`, `enic_ethtool.c`, `enic_pp.c`, and the large `enic_main.c` into one driver image with the lower-level vNIC resource/queue implementation.

## Risks
Ordering in `enic-y` rarely matters for normal C linkage, but missing objects will cause unresolved symbols across this tightly coupled driver. Adding conditional objects would need matching Kconfig dependencies.

## Test/build signals
With `CONFIG_ENIC=m`, the expected artifact is an `enic.ko` module containing all listed object files. Link failures would reveal stale prototypes, missing helper implementations, or mismatched optional configuration guards.
