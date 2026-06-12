# Research: sources/linux/drivers/net/fddi/skfp/Makefile

## Purpose

This Makefile builds the SysKonnect FDDI PCI adapter driver. It connects the `CONFIG_SKFP` Kconfig option to the `skfp.o` composite object and lists the individual object files that make up the driver.

It also documents why warning cleanup is intentionally avoided: the hardware module source is shared with other drivers and projects, so Linux-specific cleanup could make shared maintenance harder.

## Important APIs and Data Structures

- `obj-$(CONFIG_SKFP) += skfp.o` is the kernel build-system entry that includes the driver only when `CONFIG_SKFP` is enabled.
- `skfp-objs := ...` defines `skfp.o` as a composite object assembled from driver, hardware, SMT, queue, timer, policy, and ring-management source objects.
- `ccflags-y := -DPCI -DMEM_MAPPED_IO -Wno-strict-prototypes` adds per-directory compile flags for this driver.

The Makefile does not define C APIs or data structures directly, but it determines which translation units participate in the linked driver and which compile-time feature macros they see.

## Control Flow

Kernel build control enters this Makefile when the parent FDDI networking build descends into `skfp`. If `CONFIG_SKFP` is enabled, Kbuild builds each object named in `skfp-objs`, then links them into `skfp.o`.

The object order starts with `skfddi.o`, then hardware and SMT implementation files such as `hwmtm.o`, `fplustm.o`, `smt.o`, `cfm.o`, `ecm.o`, `pcmplc.o`, `pmf.o`, `queue.o`, `rmt.o`, `smtdef.o`, `smtinit.o`, `smttimer.o`, `srf.o`, `hwt.o`, `drvfbi.o`, and `ess.o`. The compile flags apply while these objects are built.

## Dependencies

- Depends on the Linux Kbuild object syntax and the `CONFIG_SKFP` configuration symbol.
- Depends on all listed `.c` files existing in the same directory and producing the corresponding `.o` files.
- The source files are compiled with `PCI` and `MEM_MAPPED_IO` macros defined, so their conditional code depends on these symbols.
- Warning handling depends on compiler support for `-Wno-strict-prototypes`.

## Integration Points

- The parent FDDI Makefile is expected to descend into this subdirectory and include this Makefile's object rules.
- `CONFIG_SKFP` links this driver into the kernel or module build depending on the selected configuration mode.
- The compile flags are the Makefile's main integration contract with the C sources, selecting PCI and memory-mapped I/O behavior.
- The comment establishes a maintenance integration constraint: shared hardware module files should remain close to upstream/common versions rather than being cleaned up solely for Linux warnings.

## Risks

- Adding, removing, or reordering objects can break unresolved-symbol dependencies or initialization assumptions across the driver.
- The warning suppression can hide strict-prototype issues in Linux builds, but the comment indicates this is a deliberate tradeoff for shared-source compatibility.
- The hardcoded `PCI` and `MEM_MAPPED_IO` defines mean this build recipe is specialized; using the same sources for a non-PCI or port-I/O variant would require a different build contract.
- If any listed source file is renamed or removed without updating `skfp-objs`, the build fails.

## Test and Build Signals

- The primary signal is a successful kernel build with `CONFIG_SKFP` enabled, producing `skfp.o` from the full `skfp-objs` list.
- Compile command lines should include `-DPCI`, `-DMEM_MAPPED_IO`, and `-Wno-strict-prototypes`.
- A negative control is a build with `CONFIG_SKFP` disabled, where this driver object should not be linked.
- Because this Makefile intentionally leaves some warnings uncleaned, build validation should distinguish expected suppressed prototype warnings from new errors or unrelated warnings.
