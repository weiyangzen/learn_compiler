# Research: sources/linux/arch/powerpc/platforms/ps3/Makefile

## Purpose
This Makefile defines which PS3 platform objects are always built and which are conditional on configuration.

## Important APIs/Data Structures
- `obj-y += setup.o mm.o time.o hvcall.o htab.o repository.o` establishes the base PS3 platform core.
- `obj-y += interrupt.o exports.o os-area.o` adds interrupt virtualization, LV1 symbol exports, and OS-area persistence.
- `obj-y += system-bus.o` and `obj-y += device-init.o` ensure bus support and device discovery are always present.
- `obj-$(CONFIG_PPC_EARLY_DEBUG_PS3GELIC) += gelic_udbg.o`
- `obj-$(CONFIG_SMP) += smp.o`
- `obj-$(CONFIG_SPU_BASE) += spu.o`

## Control Flow
There is no runtime flow here, but the file defines the composition of the PS3 platform binary. The unconditional objects correspond to platform bring-up, hypervisor-call wrappers, address-space management, repository access, interrupt delivery, and device registration. The conditional objects tie in optional early GELIC debug output, SMP support, and SPU platform support.

## Dependencies
- Consumes configuration symbols from `Kconfig`.
- Assumes the architecture build will link these objects into the PS3 machine image when `PPC_PS3` is enabled.

## Integration Points
- The object list is the bridge between the PS3 Kconfig options and the actual source files.
- The unconditional inclusion of `hvcall.o` and `exports.o` shows that LV1 wrappers are part of the base platform contract.
- Conditional inclusion of `gelic_udbg.o` matches the early-debug use case described in the code.

## Risks
- Because `device-init.o` is always built, runtime guards inside the code must reject non-PS3 firmware safely.
- Any mismatch between config-gated declarations in headers and this object selection would produce link failures.

## Test/Build Signals
- This file is the authoritative build signal for which platform sources are part of the PS3 image.
- `obj-$(CONFIG_SMP)` and `obj-$(CONFIG_SPU_BASE)` reveal the expected feature partitioning without reading runtime code.
