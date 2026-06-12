# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvkm/subdev/clk.h

## Purpose
This NVKM subdevice header declares the public interface for clock domains, performance states, boost policy, and power-source state. It embeds or builds on `struct nvkm_subdev` and exports generation-specific constructors plus helper operations used by engines, display code, memory management, and firmware paths.

## Important APIs/Data Structures
- Data structures: `nvbios_pll`, `nvkm_pll_vals`, `nvkm_cstate`, `list_head`, `nvkm_pstate`, `nvkm_domain`, `nvkm_clk`, `nvkm_clk_func`, `nvkm_subdev`, `work_struct`, `nvkm_device`.
- Enums: `nv_clk_src`, `nvkm_pcie_speed`, `nvkm_subdev_type`.
- Functions/prototypes: `nvkm_clk_read`, `nvkm_clk_ustate`, `nvkm_clk_astate`, `nvkm_clk_dstate`, `nvkm_clk_tstate`, `nvkm_clk_pwrsrc`, `nv04_clk_new`, `nv40_clk_new`, `nv50_clk_new`, `g84_clk_new`, `mcp77_clk_new`, `gt215_clk_new`, `gf100_clk_new`, `gk104_clk_new`, `gk20a_clk_new`, `gm20b_clk_new`, `gp10b_clk_new`.
- Macros/constants: `__NVKM_CLK_H__`, `NVKM_CLK_CSTATE_DEFAULT`, `NVKM_CLK_CSTATE_BASE`, `NVKM_CLK_CSTATE_HIGHEST`, `NVKM_CLK_DOM_FLAG_CORE`, `NVKM_CLK_DOM_FLAG_VPSTATE`, `NVKM_CLK_BOOST_NONE`, `NVKM_CLK_BOOST_BIOS`, `NVKM_CLK_BOOST_FULL`.

## Control Flow
This header defines subdevice lifecycle and helper operations for clock domains, performance states, boost policy, and power-source state. Device setup picks a family-specific constructor, initializes an `nvkm_subdev`-based object, and later invokes helper functions for runtime actions such as interrupts, register access, firmware commands, memory mapping, or state queries as appropriate for the subdevice.

## Dependencies
- Includes: `<core/subdev.h>`, `<subdev/pci.h>`.
- Type dependencies: NVKM base objects and device/subdevice ownership; NVKM BIOS byte readers and versioned VBIOS table layouts.

## Integration Points
Integrated by `nvkm_device` construction and by engines or DRM-facing code that need clock domains, performance states, boost policy, and power-source state. The family constructors attach the subdevice to the NVKM device graph, and the helper functions expose the subdevice service to other driver layers.

## Risks
Subdevice headers couple many GPU-family implementations to shared state. Risks include mismatched constructor prototypes, stale function-table fields, incorrect interrupt or firmware ownership, and callers assuming a helper exists on every chipset when clock domains, performance states, boost policy, and power-source state may be absent or GSP-managed.

## Test/Build Signals
Build coverage from every C file that includes this header is the main signal. Family constructor references such as `nv04_clk_new`, `nv40_clk_new`, `nv50_clk_new`, `g84_clk_new`, `mcp77_clk_new`, `gt215_clk_new`, `gf100_clk_new`, `gk104_clk_new` must match their implementations and device-selection tables. Runtime validation comes from successful probe/init/fini paths on GPUs that select these constructors, plus suspend/resume and interrupt paths where applicable.
