# Research: sources/linux/block/Makefile

## Purpose
This Makefile declares how the Linux block subsystem is linked. It defines the always-built block core object list and attaches optional objects to the `CONFIG_*` symbols exported by block Kconfig.

## Important APIs/Data Structures
- `obj-y` lists the built-in block core, including `bdev.o`, `bio.o`, `blk-core.o`, `blk-mq*.o`, `genhd.o`, `badblocks.o`, `partitions/`, and related infrastructure.
- `obj-$(CONFIG_...)` conditionally adds features like `bsg.o`, `blk-cgroup.o`, `blk-throttle.o`, `mq-deadline.o`, `kyber-iosched.o`, `blk-crypto*.o`, and `holder.o`.
- `bfq-y := bfq-iosched.o bfq-wf2q.o bfq-cgroup.o` defines BFQ as a composite object before `obj-$(CONFIG_IOSCHED_BFQ) += bfq.o`.

## Control Flow
Kbuild evaluates the file declaratively:
- `obj-y` content is always linked into the built kernel when the block subsystem is built.
- `obj-$(CONFIG_...)` expands to either `obj-y`, `obj-m`, or nothing depending on the symbol's state.
- The BFQ stanza uses Kbuild's composite-object pattern so one config symbol controls several source files as a single logical module/object.

## Dependencies
- Driven by the `CONFIG_*` symbols declared in `sources/linux/block/Kconfig` and `sources/linux/block/Kconfig.iosched`.
- Maps directly onto the source files in `sources/linux/block/`.
- Uses standard Kbuild semantics rather than local custom rules.

## Integration Points
- This file is the build-time bridge between configuration and actual block-layer linkage.
- It defines where `badblocks.c`, `bdev.c`, and `bfq-cgroup.c` enter the final kernel image.
- The BFQ composite entry ties scheduler configuration to the cgroup support file in this work item.

## Risks
- Ordering in `obj-y` can matter for link-time symbol resolution and initcall layout, so edits should be conservative.
- A config/file mismatch here can manifest as unresolved symbols, dead code, or silently missing subsystem pieces.
- Composite object definitions like `bfq-y` require all member files to share compatible `CONFIG` guards.

## Test/Build Signals
- `make` should include or exclude the expected `.o` files based on config state.
- The most direct validation is inspecting generated built objects or link lines for block subsystem targets.
- There are no runtime tests in the file itself; failures usually show up as Kbuild link errors or missing runtime functionality.
