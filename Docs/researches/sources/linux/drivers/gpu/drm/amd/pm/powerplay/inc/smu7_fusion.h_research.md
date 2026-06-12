# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_fusion.h

## Purpose
This header defines the packed SMC ABI for SMU7 fusion/APU-style systems. Unlike the discrete table, it focuses on graphics and GIO/LCLK DPM, VDDNB-oriented voltage fields, multimedia clocks, NB DPM policy, and a separate GIO DPM table.

## Important APIs/Data Structures
Key types include `SMU7_SoftRegisters`, `SMU7_Fusion_GraphicsLevel`, `SMU7_Fusion_GIOLevel`, `SMU7_Fusion_UvdLevel`, `SMU7_Fusion_ExtClkLevel`, `SMU7_Fusion_ACPILevel`, `SMU7_Fusion_NbDpm`, `SMU7_Fusion_StateInfo`, `SMU7_Fusion_DpmTable`, and `SMU7_Fusion_GIODpmTable`. The main DPM table contains graphics and GIO PID controllers, graphics/ACPI/UVD/VCE/ACP/SAMU levels, boot levels, intervals, graphics clock-slow controls, FPS thresholds, display CAC, low-SCLK interrupt threshold, and DRAM logging addresses.

## Control Flow
There is no executable control flow. The firmware behavior is described by tables for graphics, GIO, NB power states, multimedia clocks, and ACPI state. The separate `SMU7_Fusion_GIODpmTable` represents GIO-specific enablement, voltage change, boot/current/target state, and thermal throttle state.

## Dependencies
It includes `smu7.h` and uses SMU7 common limits such as `SMU__NUM_SCLK_DPM_STATE`, `SMU7_MAX_LEVELS_UVD`, and external clock limits. It defines fusion DTE dimensions with CPU, GPU, and non-thermal entities. Packing is unconditional.

## Integration Points
This header integrates APU graphics DPM with northbridge/GIO policy, VDDNB voltage requirements, display PHY configuration, multimedia block clocks, DRAM logging, and thermal throttling. GIO table fields connect LCLK DPM to voltage and thermal policy.

## Risks
Fusion and discrete SMU7 structures share names such as `SMU7_SoftRegisters` but have different field layouts, so they cannot be mixed freely. Voltage fields are VDDNB-centric rather than VDDC/MVDD-centric. `CurrenttState` appears misspelled but is ABI-visible and should not be renamed casually.

## Test/Build Signals
Build should confirm the active include path is fusion-specific and avoids discrete `SMU7_SoftRegisters` redefinition. Runtime validation would include graphics and GIO DPM transitions, NB DPM state handling, multimedia boot levels, thermal throttle reporting, and DRAM logging address use.
