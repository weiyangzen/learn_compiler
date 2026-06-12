# Research: sources/linux/drivers/clk/qcom/videocc-sm8750.c

## Purpose
This file defines the SM8750 VideoCC block. Compared with earlier generations it focuses on a single MVS0 pipeline, adds freerun and shift clocks, and uses shared Qualcomm probe metadata for PLLs, critical clocks, and post-map register programming.

## Important APIs/Data Structures
- `video_cc_pll0` is the only alpha PLL.
- Source clocks include AHB, MVS0, sleep, and XO.
- Branches expose normal, freerun, and shift outputs for MVS0 and MVS0C.
- `video_cc_sm8750_resets[]` covers block BCRs and several clock ARES lines.
- `video_cc_sm8750_driver_data` provides the PLL list, critical CBCRs, and `clk_regs_configure`.
- `clk_sm8750_regs_configure()` writes shifter-completion and control bits after mapping.

## Control Flow
Probe is thin and directly calls `qcom_cc_probe()`. The shared probe path uses `video_cc_sm8750_desc`, configures the PLL, applies `clk_sm8750_regs_configure()`, and registers clocks, resets, and GDSCs. Driver registration uses `subsys_initcall()` plus an explicit `module_exit()`.

## Dependencies
It depends on Qualcomm CC common code with driver-data support, RPM-backed probing, branch/divider/mux helpers, reset/GDSC support, and `dt-bindings/clock/qcom,sm8750-videocc.h`.

## Integration Points
The OF compatible is `qcom,sm8750-videocc`. Multimedia clients consume clock and reset IDs, and the power framework consumes the two GDSCs.

## Risks
The custom register programming is highly SoC-specific; wrong offsets or masks would cause failures that generic clock registration would not detect. The file also assumes the shared probe path honors its driver-data callbacks.

## Test/Build Signals
Build signals come from successful linkage against Qualcomm CC core interfaces. Runtime signals are successful early registration via `subsys_initcall`, correct custom register writes, and functional freerun/shift clock behavior.
