# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/Kbuild

## Purpose
Declares the NVKM clock subdevice object list, covering base clock logic, chipset-specific implementations, Tegra/GK20A support, optional devfreq support, and PLL helpers.

## Important APIs/Data Structures
- Objects/functions: `nvkm/subdev/clk/base.o`, `nvkm/subdev/clk/nv04.o`, `nvkm/subdev/clk/nv40.o`, `nvkm/subdev/clk/nv50.o`, `nvkm/subdev/clk/g84.o`, `nvkm/subdev/clk/gt215.o`, `nvkm/subdev/clk/mcp77.o`, `nvkm/subdev/clk/gf100.o`, `nvkm/subdev/clk/gk104.o`, `nvkm/subdev/clk/gk20a.o`, `nvkm/subdev/clk/gm20b.o`, `nvkm/subdev/clk/gp10b.o`, `nvkm/subdev/clk/gk20a_devfreq.o`, `nvkm/subdev/clk/pllnv04.o`, `nvkm/subdev/clk/pllgt215.o`.
- Data structure: `nvkm-y` is the aggregate object list for the nouveau NVKM built-in object.

## Control Flow
Kbuild appends core and per-generation clock objects to `nvkm-y`. The only conditional entry in this file is `gk20a_devfreq.o`, which is included when `CONFIG_PM_DEVFREQ` is enabled.

## Dependencies
Depends on parent nouveau Kbuild aggregation and on kernel configuration for the devfreq conditional. The object set ties clock code to PLL helper files and per-chip implementations.

## Integration Points
This file is the build-side integration point that makes NVKM clock constructors and PLL routines available to the broader nouveau device initialization path.

## Risks
Misordered or missing object entries can surface as unresolved symbols or missing chipset support. Conditional devfreq linkage must match header and call-site expectations in GK20A clock code.

## Test/Build Signals
Primary signal is nouveau kernel build success across configurations with and without `CONFIG_PM_DEVFREQ`. Runtime validation belongs to clock probing, PLL calculation, and frequency transition paths in the compiled objects.
