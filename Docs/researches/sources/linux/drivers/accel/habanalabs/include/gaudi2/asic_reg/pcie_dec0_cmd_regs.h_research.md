# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_regs.h

## Purpose
This header provides the address map for the PCIe-side decoder command block `PCIE_DEC0_CMD`. It defines the `SWREG` window that software uses to configure, trigger, and monitor decoder command-buffer execution.

## Important APIs/Data Structures
The interface consists of `mmPCIE_DEC0_CMD_SWREG0` through `mmPCIE_DEC0_CMD_SWREG26`, plus `SWREG64` and `SWREG65`. Taken with the companion mask header, these addresses represent a compact register file for version/build info, interrupt source routing, command buffer address and length, AXI statistics, timeout control, trigger/reset control, and miscellaneous scratch registers.

## Control Flow
The expected control flow is register-file based: program command buffer metadata into `SWREG20-22`, configure IDs and policy in `SWREG23`, choose timeout and interrupt behavior via `SWREG18-19` and `SWREG25`, then trigger work with `SWREG16`. During or after execution, software inspects counters and state in `SWREG3-17`, optionally using `SWREG26` for execution identification. The header only supplies offsets; field semantics come from `pcie_dec0_cmd_masks.h`.

## Dependencies
This file depends on the mask header for usable bitfield operations and on surrounding PCIe/video-decoder infrastructure for meaning. It is also aggregated by `gaudi2_regs.h`.

## Integration Points
Driver code that launches or debugs decoder commands over PCIe integrates here. The block sits near `pcie_vdec0_brdg_ctrl_*` headers, suggesting it is part of the PCIe-to-video-decoder control path.

## Risks
Raw use of `SWREG` addresses without the mask header is brittle. Another risk is assuming these registers are memory-like scratch space when many are clearly active control and status fields. Addressing the wrong `SWREG` can easily change engine state rather than just inspect it.

## Test/Build Signals
Compile-time signal is macro availability. Runtime confidence would come from successfully triggering decoder command execution, seeing counters and state bits change at the documented `SWREG` offsets, and matching interrupt outcomes to the configured command flow.
