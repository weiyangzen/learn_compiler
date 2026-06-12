# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/top/Kbuild

## Purpose
Declares the Nouveau TOP subsystem object list for topology parsing backends.

## Important APIs and Data Structures
- Build entries: `nvkm-y += nvkm/subdev/top/base.o`, `nvkm-y += nvkm/subdev/top/gk104.o`, `nvkm-y += nvkm/subdev/top/ga100.o`.
- Data shape is declarative Kbuild syntax rather than runtime C/Rust structures.

## Control Flow
- The file is declarative: Kbuild evaluates the listed object assignments and conditional lines to choose which objects enter the driver build.
- Important build lines visible here are `nvkm-y += nvkm/subdev/top/base.o`, `nvkm-y += nvkm/subdev/top/gk104.o`, `nvkm-y += nvkm/subdev/top/ga100.o`.

## Dependencies
- Depends on TOP device descriptors and register reads that expose per-engine reset, interrupt, fault, and address metadata.

## Integration Points
- Integrates with engine discovery by publishing TOP-derived addresses, reset IDs, interrupt masks, and fault IDs to other Nouveau subsystems.
- Generation parsers feed a common device list queried later by subsystem constructors.

## Risks
- TOP parsing drives engine discovery; an incorrect type/instance/reset/fault mapping can misconfigure unrelated Nouveau subdevices later.
- Unknown table encodings need conservative handling because parser mistakes pollute the shared device list.

## Test and Build Signals
- Build signal is that the expected objects are present in the compiled driver for the enabled configuration.
- Review signal is matching object names to the source files in this report set without introducing unrelated build coverage.
