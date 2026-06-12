# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.c

## Purpose
`mdp5_cfg.c` provides static hardware configuration tables for supported MDP5 revisions and selects the active table during KMS initialization.

## Important APIs/Data Structures
`struct mdp5_cfg_handler` stores the selected minor revision and `struct mdp5_cfg`. The exported global `mdp5_cfg` is used by generated register helpers. Static `struct mdp5_cfg_hw` tables describe MDP caps, SMP blocks, CTLs, pipe counts/bases/caps, mixers, DSPP/AD/PP/CDM/DSC/WB/INTF blocks, performance factors, and max clocks for revisions such as msm8x26, msm8x74, apq8084, msm8x16, msm8x36, msm8x94, msm8x96, msm8x76, msm8x53, msm8917, and msm8937.

## Control Flow
`mdp5_cfg_init()` allocates a handler, selects a handler array by major version, scans for the minor revision, assigns the global `mdp5_cfg` pointer, stores the selected config in the handler, and errors on unexpected major/minor values. Getter functions return the selected hardware config, mutable config wrapper, and revision.

## Dependencies
It depends on `mdp5_kms.h` and `mdp5_cfg.h` for enums, capability bits, and register-consumer structures.

## Integration Points
MDP5 KMS initialization calls `mdp5_cfg_init()` after reading hardware revision. CTL, mixer, plane, SMP, encoder, and performance code consume the selected config to size pools and program registers.

## Risks
The global `mdp5_cfg` must be initialized before generated register macros relying on dynamic offsets are used. Table mistakes are high impact: wrong bases, counts, flush masks, SMP clients, or mixer pairs can break modesets. Some configs omit optional blocks, so consumers must handle zero counts.

## Test/Build Signals
Build validates initializer fields against `mdp5_cfg_hw`. Runtime signals include correct `MDP5: <name> hw config selected` logs, no `unexpected MDP` errors, and successful downstream initialization of CTLs, mixers, SMP, pipes, and interfaces for the chosen revision.
