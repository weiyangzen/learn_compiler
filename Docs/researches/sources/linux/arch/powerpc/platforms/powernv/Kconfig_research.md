# Research: sources/linux/arch/powerpc/platforms/powernv/Kconfig

## Purpose
This Kconfig file defines the top-level PowerNV platform option and a small set of related feature toggles. It establishes which architectural capabilities and subordinate drivers are enabled for non-virtualized IBM OpenPOWER systems.

## Important APIs/Data Structures
- `config PPC_POWERNV`: the core platform boolean controlling PowerNV support.
- `config OPAL_PRD`: tristate for the OPAL processor recovery diagnostics driver.
- `config PPC_MEMTRACE`: boolean enabling runtime trace-memory allocation.
- `config SCOM_DEBUGFS`: boolean exposing SCOM controllers via debugfs.
- The significant "API" here is the set of `select`, `depends on`, and default relationships that shape the rest of the build.

## Control Flow
- Selecting `PPC_POWERNV` pulls in platform prerequisites such as native XICS/XIVE interrupt support, OPAL-friendly boot assumptions, SMP, MSI, doorbells, and CPU frequency support.
- `OPAL_PRD` becomes available only when `PPC_POWERNV` is enabled.
- `PPC_MEMTRACE` further requires `MEMORY_HOTPLUG` and `CONTIG_ALLOC`, reflecting its runtime memory isolation model.
- `SCOM_DEBUGFS` is independent of `PPC_POWERNV` in this file but is gated on `DEBUG_FS`.

## Dependencies
- Global PowerPC architecture symbols such as `PPC64`, `PPC_BOOK3S`, MMU mode options, interrupt controller support, and memory-management features.
- The downstream PowerNV object list in the corresponding `Makefile`.

## Integration Points
- Drives whether the `arch/powerpc/platforms/powernv` code is compiled at all.
- Enables feature files such as `memtrace.c` and `opal-prd.o` through config symbols consumed by the `Makefile`.
- Encodes platform assumptions used across the PowerNV boot and runtime stack, especially interrupt and MMU mode support.

## Risks
- Broad `select` usage means enabling `PPC_POWERNV` forces many subsystems on, which reduces configuration flexibility.
- `PPC_MEMTRACE` depends on runtime memory hotplug primitives; enabling it on unsupported configurations would be misleading, so the dependencies are critical.
- If downstream object lists drift from the Kconfig symbols, dead or unreachable code can accumulate.

## Test/Build Signals
- Build visibility comes directly from `make menuconfig` and the presence of generated config symbols.
- `default y` on `PPC_POWERNV` means supported kernels enable the platform unless a builder opts out.
- Successful compilation of conditional objects in `arch/powerpc/platforms/powernv/Makefile` is the strongest indirect validation.
