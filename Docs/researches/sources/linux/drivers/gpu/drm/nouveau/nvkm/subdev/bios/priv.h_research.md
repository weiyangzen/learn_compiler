# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/bios/priv.h

## Purpose
Defines the private BIOS subdev interface used by shadowing backends and the BIOS base code. It is the internal contract for reading VBIOS images from ROM, RAMIN, ACPI, PCI, platform, firmware, or Open Firmware sources.

## Important APIs/Data Structures
- This file has no C symbols; its API surface is the Kbuild object list consumed by the parent build.
- Local includes: `<subdev/bios.h>`.
- Data structures and declarations in this header define the local ABI used by sibling translation units.

## Control Flow
The header does not execute code. It provides `nvkm_bios()` container access, declares `struct nvbios_source`, exposes `nvbios_extend()` and `nvbios_shadow()`, and publishes extern descriptors for each shadow source.

## Dependencies
Depends on `subdev/bios.h` for `struct nvkm_bios` and kernel/NVKM types used by the source callbacks. Each shadow backend fills this struct with init/read/fini/size behavior and policy flags.

## Integration Points
Included by `base.c`, `shadow.c`, and shadow backend files. It allows the common scanner to treat all BIOS image sources uniformly while preserving backend-specific setup and cleanup.

## Risks
The callback contract is pointer- and size-sensitive: a bad `read` return, inconsistent `size`, or incorrect policy flag can make the scanner accept corrupt images or reject valid ones. Since this is private ABI inside the driver, any struct change requires coordinated backend updates.

## Test/Build Signals
Compile-time signal is all BIOS shadow objects building against the same struct definition. Runtime signals are successful `nvbios_shadow()` source selection, checksum handling, and absence of leaks across init/fini paths.
