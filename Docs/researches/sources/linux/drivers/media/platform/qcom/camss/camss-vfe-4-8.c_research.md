# Research: sources/linux/drivers/media/platform/qcom/camss/camss-vfe-4-8.c

## Purpose
This file implements Gen1 VFE 4.8 hardware operations. It provides the VFE 4.8 register-map variant of reset, CAMIF/PIX setup, RDI WM setup, xbar routing, interrupts, QoS/DS, and the Gen1 callback table consumed by common VFE code.

## Important APIs/Data Structures
The exported `vfe_ops_4_8` table installs `vfe_ops_gen1_4_8`, shared Gen1 ISR ops, and shared Gen1 video ops. The file defines hardware callbacks for WM line/frame programming, bus connect/disconnect, xbar, RDI CID, reg update, IRQ enable, demux/scale/crop/clamp, CAMIF config/command, module config, CGC override, UB sizing, QoS, DS, and violation read.

## Control Flow
Global reset writes VFE 4.8 reset bits. Common Gen1 streaming invokes this file's callbacks to set WM registers, connect WMs to RDI or PIX paths, configure format-dependent demux/scaler/crop state, enable modules, and issue register updates. The ISR reads and clears VFE status, dispatches reset/violation/halt/reg-update/SOF/composite/WM-done events, then common ISR ops complete waits and buffers.

## Dependencies
The file depends on `camss.h`, `camss-vfe.h`, Linux interrupt/MMIO/iopoll APIs, V4L2 pixel formats, and media-bus codes. It uses shared helpers such as `vfe_calc_interp_reso()`, `vfe_vbif_apply_settings()` where applicable, `vfe_gen1_enable()`, `vfe_gen1_disable()`, and `vfe_gen1_halt()`.

## Integration Points
The VFE core selects this file via SoC-specific `vfe_hw_ops`. It shares the Gen1 streaming model with VFE 4.1/4.7 but supplies VFE 4.8-specific offsets, UB sizes, DS/QoS settings, and WM enable behavior. It integrates with capture buffer flow through shared Gen1 video ops.

## Risks
Because this is a near-sibling of other Gen1 VFE files, regressions can arise from copying fixes to one hardware version but not this one. Format-dependent word-per-line and chroma scaling/crop calculations need coverage for each supported pixel format. Hardware resource tables must provide the right version because offsets are not runtime-probed.

## Test/Build Signals
Signals include clean reset and halt acknowledgements, successful PIX/RDI streaming, correct multi-plane frame sizes and strides, no CAMIF stop timeout, and no violation or bus overflow messages. Build signals include complete `vfe_ops_gen1_4_8` and `vfe_ops_4_8` table initialization.
