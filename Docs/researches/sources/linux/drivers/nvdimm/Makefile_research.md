# Research: sources/linux/drivers/nvdimm/Makefile

## Purpose
This Makefile maps NVDIMM Kconfig symbols to compiled objects and defines the component lists for libnvdimm, PMEM, BTT, and legacy/platform persistent-memory drivers.

## Important APIs/data structures
Top-level object mappings include `CONFIG_LIBNVDIMM` to `libnvdimm.o`, `CONFIG_BLK_DEV_PMEM` to `nd_pmem.o`, `CONFIG_ND_BTT` to `nd_btt.o`, `CONFIG_X86_PMEM_LEGACY` to `nd_e820.o`, `CONFIG_OF_PMEM` to `of_pmem.o`, `CONFIG_VIRTIO_PMEM` to `virtio_pmem.o nd_virtio.o`, `CONFIG_RAMDAX` to `ramdax.o`, and `CONFIG_NVDIMM_TEST_BUILD` to a tools testing `iomap.o`.

`libnvdimm-y` includes core bus, DIMM, region, namespace, label, and badrange support, with conditional additions for perf events, namespace claiming, BTT devices, PFN devices, DAX devices, and security.

## Control flow
There is no runtime control flow. Kbuild expands the `*-y` component lists into composite objects based on enabled symbols. Conditional `libnvdimm-$(CONFIG_...)` lines add feature-specific source files to the core library object.

## Dependencies
The file depends on symbols defined in `drivers/nvdimm/Kconfig` and other architecture/platform Kconfig files such as `CONFIG_X86_PMEM_LEGACY`, `CONFIG_VIRTIO_PMEM`, and `CONFIG_PERF_EVENTS`. The test-build object references `../../tools/testing/nvdimm/test/iomap.o`.

## Integration points
This file ties NVDIMM configuration to concrete source files. `badrange.o` is always part of `libnvdimm.o` when `CONFIG_LIBNVDIMM` is built, making bad-range tracking part of the core libnvdimm library.

## Risks
Composite-object membership must match Kconfig dependencies. If a feature source is omitted from the conditional list, the feature can configure but fail to link; if included without the right dependency, symbols or headers may be missing. The tools test path is relative and depends on repository layout.

## Test/build signals
Build output should show the relevant composite objects and component files for enabled symbols. `libnvdimm.o` should include `badrange.o`; `nd_pmem.o`, `nd_btt.o`, and platform-specific objects appear only when their config symbols are enabled.
