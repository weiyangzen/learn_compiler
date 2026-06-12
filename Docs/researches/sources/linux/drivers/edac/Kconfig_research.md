# Research: sources/linux/drivers/edac/Kconfig

## Purpose

This Kconfig file defines the EDAC subsystem menu and the per-driver build switches for Linux EDAC support. It establishes the top-level `EDAC` feature, optional subsystem features such as scrub/ECS/memory-repair support, and the hardware-specific selectors that enable individual EDAC drivers including `EDAC_AMD64`, `EDAC_AL_MC`, `EDAC_AMD76X`, `EDAC_ALTERA`, and `EDAC_CORTEX_A72`.

## Important APIs/Data Structures

- Kconfig symbols are the primary interface: `EDAC`, `EDAC_DEBUG`, `EDAC_DECODE_MCE`, `EDAC_GHES`, `EDAC_SCRUB`, `EDAC_ECS`, `EDAC_MEM_REPAIR`.
- Hardware-driver symbols covered by this work item:
- `EDAC_AMD64`: AMD64 memory-controller EDAC, depends on `AMD_NB`, `AMD_NODE`, and `EDAC_DECODE_MCE`.
- `EDAC_AL_MC`: Annapurna Labs memory-controller EDAC, depends on `ARCH_ALPINE || COMPILE_TEST`.
- `EDAC_AMD76X`: legacy AMD 76x PCI EDAC, depends on `PCI && X86_32`.
- `EDAC_ALTERA`: global enable for SoCFPGA/Altera ECC support, depends on `EDAC=y && ARCH_INTEL_SOCFPGA`.
- `EDAC_CORTEX_A72`: ARM64 Cortex-A72 cache EDAC.
- The subordinate Altera symbols (`EDAC_ALTERA_SDRAM`, `EDAC_ALTERA_L2C`, `EDAC_ALTERA_OCRAM`, `EDAC_ALTERA_*`) are important because they gate code paths inside `altera_edac.c`.

## Control Flow

The control flow is declarative rather than procedural:

- `menuconfig EDAC` gates the rest of the file under `if EDAC`.
- Common subsystem features are defined first so later drivers can depend on them.
- Driver symbols then selectively expose platform support based on architecture and subsystem prerequisites.
- Some options carry build-shape implications:
- `EDAC_ALTERA` is `bool` and requires `EDAC=y`, forcing the Altera support built-in rather than modular.
- `EDAC_AMD64` depends on `EDAC_DECODE_MCE`, which in turn depends on AMD MCE infrastructure, so the AMD64 driver is intentionally coupled to MCE decoding support.

## Dependencies

- Global subsystem dependency: `HAS_IOMEM && EDAC_SUPPORT && RAS`.
- Firmware-first interaction: `EDAC_GHES` depends on `ACPI_APEI_GHES` and is documented as racing with hardware-driven EDAC if both are active.
- Platform-specific dependencies for this subset:
- x86 AMD northbridge/node support for `EDAC_AMD64`.
- PCI and 32-bit x86 for `EDAC_AMD76X`.
- SoCFPGA architecture and built-in EDAC for `EDAC_ALTERA`.
- ARM64 for `EDAC_CORTEX_A72`.

## Integration Points

- Integrates directly with `drivers/edac/Makefile`, where these symbols decide which objects are built.
- Encodes runtime expectations documented in help text, for example:
- `EDAC_AMD64` exposes sysfs injection files when `EDAC_DEBUG` is enabled.
- `EDAC_ALTERA_SDRAM` expects SDRAM initialization to have happened before Linux boots.
- `EDAC_GHES` changes ownership of error reporting toward firmware-first handling.

## Risks

- Dependency chains are strict and easy to misread. For example, `EDAC_AMD64` quietly requires `EDAC_DECODE_MCE`, so disabling MCE decode disables the memory-controller driver too.
- The built-in-only `EDAC_ALTERA` design can surprise integrators expecting module builds.
- Help text documents operational assumptions that are not enforced here, such as firmware/bootloader ECC initialization. A valid config can still produce a non-functional runtime if platform firmware is wrong.
- Because this file mixes many unrelated architectures, refactors can accidentally loosen or tighten platform visibility for the wrong driver.

## Test/Build Signals

- The strongest build signals are the `depends on` clauses and symbol types (`bool` vs `tristate`).
- This file advertises optional debug/testing surfaces:
- `EDAC_DEBUG` selects `DEBUG_FS`.
- `EDAC_AMD64` documents debugfs/sysfs error injection support.
- There are no executable tests in the file; validation happens indirectly through `make oldconfig/menuconfig` behavior and whether the matching objects become reachable in `drivers/edac/Makefile`.
