# Research: sources/linux/arch/powerpc/perf/Makefile

## Purpose
Defines which PowerPC perf support objects are built for different architecture and configuration combinations. It is the build-time switchboard for callchain support, Book3S PMUs, Freescale embedded PMUs, hypervisor PMUs, and architecture-specific helpers such as BHRB support.

## Important APIs/data structures
- `obj-y`, `obj32-*`, and `obj64-*` lists determine unconditional and conditional compilation units.
- Key selections include `callchain.o`, `callchain_$(BITS).o`, `core-book3s.o`, `core-fsl-emb.o`, `e500-pmu.o`, `e6500-pmu.o`, `generic-compat-pmu.o`, `bhrb.o`, and hypervisor PMU files such as `hv-24x7.o` and `hv-common.o`.

## Control flow
- Base callchain and perf register support are always built for the perf directory.
- `CONFIG_PPC_PERF_CTRS` selects the Book3S perf core and then adds 32-bit or 64-bit PMU model implementations based on word size.
- `CONFIG_FSL_EMB_PERF_EVENT*` selects the embedded perf core and the SoC-family PMU descriptions.
- `CONFIG_HV_PERF_CTRS` selects hypervisor-backed PMUs and common capability helpers.
- Final `obj-$(CONFIG_PPC64)` / `obj-$(CONFIG_PPC32)` lines materialize the architecture-width specific object lists.

## Dependencies
- Depends on Kconfig symbols for PowerPC perf, Freescale embedded perf, hypervisor perf, VPA PMU, KVM HV PMU, and PPC 8xx support.
- Encodes a dependency on `$(BITS)` expansion for width-specific callchain objects.

## Integration points
- Determines whether source files like `core-book3s.c`, `core-fsl-emb.c`, `hv-24x7.c`, and `8xx-pmu.c` are compiled into the architecture perf subsystem.
- Couples BHRB assembly support (`bhrb.o`) to 64-bit Book3S perf builds.
- Governs which PMU implementation will be available for runtime registration on a given kernel configuration.

## Risks
- Misconfigured object lists can silently omit a PMU backend or build incompatible combinations.
- The file assumes width/config relationships, such as BHRB being only relevant on 64-bit Book3S builds.
- Because several PMUs register under the `"cpu"` name, build-time selection must remain mutually sensible for a target platform.

## Test/build signals
- The file itself is the primary build signal: object inclusion is entirely Kconfig- and width-driven.
- Presence of `generic-compat-pmu.o`, `hv-24x7.o`, and `8xx-pmu.o` in this file confirms those sources are first-class architecture PMU components, not dead code.
