# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb4vf/Makefile

## Purpose

This Makefile wires the Chelsio T4/T5/T6 SR-IOV Virtual Function Ethernet driver into the Linux kernel build. It defines the `cxgb4vf` module/object and the three compilation units that make it up.

## Important APIs/Data Structures

- `obj-$(CONFIG_CHELSIO_T4VF) += cxgb4vf.o` conditionally builds the VF driver when `CONFIG_CHELSIO_T4VF` is enabled.
- `cxgb4vf-objs := cxgb4vf_main.o t4vf_hw.o sge.o` states that the final `cxgb4vf.o` object is linked from the main Linux-facing driver, the VF hardware/firmware helper implementation, and the SGE queue/data path implementation.

## Control Flow

The file participates in kbuild rather than runtime control flow:

1. Kconfig selects or omits `CONFIG_CHELSIO_T4VF`.
2. If enabled, kbuild schedules `cxgb4vf.o`.
3. kbuild compiles `cxgb4vf_main.c`, `t4vf_hw.c`, and `sge.c` into objects.
4. kbuild links those objects into the `cxgb4vf` driver object/module.

## Dependencies

The Makefile depends on the kernel kbuild variable conventions `obj-*` and `<module>-objs`. It directly names `cxgb4vf_main.o`, `t4vf_hw.o`, and `sge.o`; in this work item only `cxgb4vf_main.c` is included for research, but the Makefile shows that the visible driver surface is intentionally split from hardware helper and SGE implementation files.

## Integration Points

- The module metadata and PCI driver registration in `cxgb4vf_main.c` become part of the built `cxgb4vf` driver through this Makefile.
- Function declarations in `adapter.h` for SGE and transmit/receive helpers are satisfied by the linked `sge.o` object.
- Firmware/device helper calls made from `cxgb4vf_main.c` are expected to be satisfied by `t4vf_hw.o`.
- Kernel configuration controls whether any of this code is present in the final kernel or module tree.

## Risks

- If `CONFIG_CHELSIO_T4VF` is disabled, none of the VF driver objects are built even if sources compile independently.
- Removing or renaming one object in `cxgb4vf-objs` would create unresolved symbols or omit required runtime behavior.
- The Makefile expresses no ordering constraints beyond the final link, so initialization dependencies must be handled in C code.
- Because this is a kbuild fragment, testing it outside the kernel build system will not exercise the intended rules.

## Test/Build Signals

- The primary signal is a kernel or module build with `CONFIG_CHELSIO_T4VF=m` or `CONFIG_CHELSIO_T4VF=y`.
- Link success verifies that symbols shared across `cxgb4vf_main.o`, `t4vf_hw.o`, and `sge.o` resolve.
- Module metadata from `cxgb4vf_main.c` should produce a loadable `cxgb4vf` driver when built as a module.
