# Research: sources/linux/drivers/infiniband/hw/mana/Makefile

## Purpose
This Makefile defines the composite object for the MANA InfiniBand/RDMA driver.

## Important APIs/data structures
- `obj-$(CONFIG_MANA_INFINIBAND) += mana_ib.o` connects the build to Kconfig.
- `mana_ib-y` links `device.o`, `main.o`, `wq.o`, `qp.o`, `cq.o`, `mr.o`, `ah.o`, `wr.o`, and `counters.o`.

## Control flow
Build control is direct: when `CONFIG_MANA_INFINIBAND` is enabled, kbuild compiles the listed translation units and links them into the single provider object.

## Dependencies
The object list assumes shared declarations in `mana_ib.h`, shadow queue helpers, counter declarations, RDMA core headers, and parent MANA/GDMA headers. No per-feature conditional object selection is present.

## Integration points
The linked object contains auxiliary driver registration (`device.o`), common resource and device operations (`main.o`), WQ/QP/CQ/MR/AH/WR verbs implementations, and RDMA hardware stats.

## Risks
Any new provider operation implemented in a new C file must be added here or symbols will be missing. The flat object list means unsupported features must be gated in code or by capabilities rather than by Makefile selection.

## Test/build signals
A successful `mana_ib.o` link confirms the operation table in `device.c` resolves to implementations from the listed files and that the shared header prototypes match definitions.
