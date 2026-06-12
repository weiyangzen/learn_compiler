# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.h

## Purpose
`mdp5_cfg.h` defines the MDP5 hardware-configuration schema and accessors used by all MDP5 submodules.

## Important APIs/Data Structures
Key constants include `MAX_CTL`, `MAX_BASES`, `MAX_SMP_BLOCKS`, `MAX_CLIENTS`, and `MDP5_INTF_NUM_MAX`. The central structure is `struct mdp5_cfg_hw`, which aggregates MDP, SMP, CTL, pipe, mixer, DSPP, AD, PP, DSC, CDM, WB, INTF, performance, and max-clock data. Helper structures describe sub-block base arrays, LM instances, pipe capabilities, CTL flush masks, SMP allocation, writeback instances, and interface connections. Accessors include `mdp5_cfg_get_hw_config()`, `mdp5_cfg_get_config()`, `mdp5_cfg_get_hw_rev()`, and `mdp5_cfg_init()`.

## Control Flow
The header defines no runtime flow besides `mdp5_cfg_intf_is_virtual()`, which classifies virtual interfaces such as writeback by enum value. Initialization and table selection occur in `mdp5_cfg.c`.

## Dependencies
It depends on `msm_drv.h` for common display definitions and relies on MDP5 enums/capability bits from the broader MDP5 headers included by implementation files.

## Integration Points
MDP5 KMS, CTL manager, mixer assignment, plane setup, SMP allocation, encoder setup, and performance calculations all consume this schema to adapt to hardware revision differences.

## Risks
The schema uses fixed-size arrays; a hardware config exceeding the constants requires code changes or will fail through warnings/errors in consumers. `mdp5_cfg_intf_is_virtual()` assumes enum ordering. The global `mdp5_cfg` declaration exposes shared mutable initialization state.

## Test/Build Signals
Compile success validates structure users and table initializers. Runtime signals include matching selected hardware revision, correct resource counts in managers, and no out-of-space warnings from CTL/SMP/mixer initialization.
