# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/vfn/Kbuild

## Purpose
Declares Nouveau virtual-function subsystem object selection, including GSP/R535 and user-object support.

## Important APIs and Data Structures
- Build entries: `nvkm-y += nvkm/subdev/vfn/base.o`, `nvkm-y += nvkm/subdev/vfn/uvfn.o`, `nvkm-y += nvkm/subdev/vfn/gv100.o`, `nvkm-y += nvkm/subdev/vfn/tu102.o`, `nvkm-y += nvkm/subdev/vfn/ga100.o`, `nvkm-y += nvkm/subdev/vfn/r535.o`.
- Data shape is declarative Kbuild syntax rather than runtime C/Rust structures.

## Control Flow
- The file is declarative: Kbuild evaluates the listed object assignments and conditional lines to choose which objects enter the driver build.
- Important build lines visible here are `nvkm-y += nvkm/subdev/vfn/base.o`, `nvkm-y += nvkm/subdev/vfn/uvfn.o`, `nvkm-y += nvkm/subdev/vfn/gv100.o`, `nvkm-y += nvkm/subdev/vfn/tu102.o`, `nvkm-y += nvkm/subdev/vfn/ga100.o`, `nvkm-y += nvkm/subdev/vfn/r535.o`.

## Dependencies
- Depends on Nouveau VFN, interrupt, user-object, and GSP/R535 interfaces where referenced by this file.

## Integration Points
- Integrates with Nouveau virtual-function support, user mapping, interrupt plumbing, and GSP/R535-managed construction where applicable.
- User-object classes expose a controlled register aperture to clients through the NVKM object model.

## Risks
- VFN user mapping and interrupt plumbing expose low-level device state; wrong aperture size, address, or interrupt masking can affect isolation and reliability.
- R535/GSP-managed paths depend on external firmware/RM contracts visible only through the called interfaces.

## Test and Build Signals
- Build signal is that the expected objects are present in the compiled driver for the enabled configuration.
- Review signal is matching object names to the source files in this report set without introducing unrelated build coverage.
