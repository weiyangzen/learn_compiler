# Research: sources/linux/arch/powerpc/platforms/ps3/platform.h

## Purpose
This header is the shared internal interface for the PS3 platform port. It collects subsystem init prototypes, repository query helpers, bus/device enums, optional feature stubs, and platform-specific declarations consumed across the PS3 source set.

## Important APIs/Data Structures
- Boot and subsystem hooks such as `ps3_hpte_init()`, `ps3_mm_init()`, `ps3_init_IRQ()`, `smp_init_ps3()`, `ps3_os_area_init()`, and `ps3_calibrate_decr()`.
- Repository enums including `enum ps3_bus_type`, `enum ps3_dev_type`, `enum ps3_interrupt_type`, and `enum ps3_reg_type`.
- `struct ps3_repository_device`, the container used by repository enumeration code.
- The large family of `ps3_repository_read_*()` helpers and optional `ps3_repository_write_*()` stubs.
- Config-gated helpers like `ps3_smp_cleanup_cpu()` and `ps3_spu_set_platform()`.

## Control Flow
The header itself has no runtime flow, but it determines how the PS3 source files call into one another. `device-init.c` relies heavily on the repository prototypes and enums, `mm.c` and `os-area.c` depend on memory and boot-data accessors, `interrupt.c` uses the IRQ prototypes, and platform setup code elsewhere uses the lifecycle hooks.

The conditional inline stubs are also part of the control design: when `CONFIG_PS3_REPOSITORY_WRITE` is disabled, all repository write helpers become no-op success returns; when SMP or SPU support is disabled, the corresponding platform hooks collapse to empty inline functions.

## Dependencies
- Pulls in `<asm/ps3.h>` for the public PS3 architecture ABI.
- Uses Linux RTC and SCSI types because some repository information maps directly to those domains.
- Configuration symbols control which declarations become real functions versus stubs.

## Integration Points
- Acts as the central internal header for the PS3 platform directory.
- Encodes repository schema details that drive device discovery and memory management.
- Provides the compile-time contracts that tie together Makefile-selected objects.

## Risks
- Because the header mixes many subsystems, drift here can create broad compile-time or semantic breakage.
- The no-op repository write stubs can hide the difference between a truly writable configuration and a build where persistence is compiled out.
- Enum values are part of the contract with repository and LV1 data, so changing them would break device classification.

## Test/Build Signals
- The number and breadth of prototypes make this the obvious cross-file coordination point for the PS3 port.
- Config-gated inline stubs reveal expected build variants without requiring callers to carry their own `#ifdef`s.
