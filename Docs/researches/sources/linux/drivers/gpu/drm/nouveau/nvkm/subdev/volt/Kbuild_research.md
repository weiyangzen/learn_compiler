# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/volt/Kbuild

## Purpose
Declares Nouveau voltage subsystem object selection, including GPIO, PWM, and generation-specific backends.

## Important APIs and Data Structures
- Build entries: `nvkm-y += nvkm/subdev/volt/base.o`, `nvkm-y += nvkm/subdev/volt/gpio.o`, `nvkm-y += nvkm/subdev/volt/nv40.o`, `nvkm-y += nvkm/subdev/volt/gf100.o`, `nvkm-y += nvkm/subdev/volt/gf117.o`, `nvkm-y += nvkm/subdev/volt/gk104.o`, `nvkm-y += nvkm/subdev/volt/gk20a.o`, `nvkm-y += nvkm/subdev/volt/gm20b.o`.
- Data shape is declarative Kbuild syntax rather than runtime C/Rust structures.

## Control Flow
- The file is declarative: Kbuild evaluates the listed object assignments and conditional lines to choose which objects enter the driver build.
- Important build lines visible here are `nvkm-y += nvkm/subdev/volt/base.o`, `nvkm-y += nvkm/subdev/volt/gpio.o`, `nvkm-y += nvkm/subdev/volt/nv40.o`, `nvkm-y += nvkm/subdev/volt/gf100.o`, `nvkm-y += nvkm/subdev/volt/gf117.o`, `nvkm-y += nvkm/subdev/volt/gk104.o`, `nvkm-y += nvkm/subdev/volt/gk20a.o`, `nvkm-y += nvkm/subdev/volt/gm20b.o`.

## Dependencies
- Depends on Nouveau voltage, BIOS voltage-map/VID data, GPIO/PWM/regulator helpers, and register accessors according to the backend.

## Integration Points
- Integrates with Nouveau power management by translating requested voltage levels into hardware-specific VID, PWM, GPIO, or regulator operations.
- BIOS-derived tables and chip-specific constructors decide the valid voltage range and backend behavior.

## Risks
- Voltage code directly affects hardware stability; wrong VID mapping, CVB calculation, or regulator/PWM programming can undervolt or overvolt the GPU.
- BIOS table formats and chip-specific coefficient tables make fallback behavior and range checks important.

## Test and Build Signals
- Build signal is that the expected objects are present in the compiled driver for the enabled configuration.
- Review signal is matching object names to the source files in this report set without introducing unrelated build coverage.
