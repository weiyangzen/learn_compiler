# Research: sources/linux/arch/powerpc/platforms/ps3/Kconfig

## Purpose
This Kconfig file defines the PS3 platform feature matrix for the PowerPC architecture tree. It enables the base `PPC_PS3` machine target and exposes optional knobs for page-table sizing, DMA behavior, repository writes, storage classes, VUART-backed services, and LPM support.

## Important APIs/Data Structures
- `config PPC_PS3` is the root platform option and selects core architectural dependencies such as `PPC_CELL` and `IRQ_DOMAIN_NOMAP`.
- `config PS3_HTAB_SIZE` controls the hash-page-table size exponent.
- `config PS3_DYNAMIC_DMA` selects per-device dynamic DMA mapping instead of the linear mapping path.
- `config PS3_VERBOSE_RESULT` enables more verbose LV1 hypercall result logging.
- `config PS3_REPOSITORY_WRITE`, `PS3_STORAGE`, `PS3_DISK`, `PS3_ROM`, `PS3_FLASH`, `PS3_VRAM`, and `PS3_LPM` gate major subsystem support.

## Control Flow
Kconfig does not execute at runtime, but it determines which PS3 compilation units and code paths exist. Turning on `PPC_PS3` permits the PS3 machine build. `PS3_ADVANCED` only affects whether extra prompts are shown. `PS3_HTAB_SIZE` feeds compile-time assertions in the memory-management code. `PS3_DYNAMIC_DMA` changes which DMA region operations `mm.c` selects. Driver-related symbols such as `PS3_PS3AV`, `PS3_SYS_MANAGER`, and the storage options decide whether downstream device registration has matching consumers.

## Dependencies
- Requires `PPC64`, `PPC_BOOK3S`, and `CPU_BIG_ENDIAN`.
- Selects USB endianness quirks and Cell support needed by the PS3 hypervisor environment.
- Ties optional settings to block, SCSI, framebuffer, and SPU support where appropriate.

## Integration Points
- The symbols defined here are consumed by the PS3 `Makefile` and multiple C sources.
- `CONFIG_PS3_HTAB_SIZE`, `CONFIG_PS3_DYNAMIC_DMA`, and `CONFIG_PS3_REPOSITORY_WRITE` materially change `mm.c` and `platform.h` behavior.
- The menu defines which PS3 drivers users can actually build and register.

## Risks
- Some options are marked experimental or expert-only, notably dynamic DMA and repository writes.
- Because many defaults are `y` or selected automatically, disabling one subsystem can have non-obvious consequences for device initialization later.

## Test/Build Signals
- The range restriction on `PS3_HTAB_SIZE` matches runtime assumptions in `mm.c`.
- `obj-$(CONFIG_...)` usage in the sibling `Makefile` is the main build-time consumer.
- The help text explicitly distinguishes flash-programmable `otheros.bld` use from kexec-loaded `vmlinux` use, which is a strong platform integration clue.
