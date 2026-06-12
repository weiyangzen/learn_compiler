# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.h

## Purpose
This header declares the brcmsmac antenna-selection module interface.

## Important APIs/Data Structures
It exposes attach/detach/init functions, `brcms_c_antsel_antcfg_get()` for TX antenna config selection, and `brcms_c_antsel_antsel2id()` for translating ucode antenna selections back to driver IDs. `struct antsel_info` remains opaque to callers.

## Control Flow
The header implies lifecycle order: attach during driver setup, initialize when hardware shared memory is ready, use selection helpers during TX/status paths, and detach during teardown.

## Dependencies
It depends on brcmsmac core types such as `struct brcms_c_info` and integer/boolean types being available in including files.

## Integration Points
The interface is consumed by main driver initialization, TX descriptor construction, AMPDU status processing, and hardware teardown paths.

## Risks
Because the state structure is opaque, callers must not allocate or inspect it directly. Passing null or uninitialized output pointers to `brcms_c_antsel_antcfg_get()` would corrupt caller state. API changes require coordinated updates in TX and attach code.

## Test/Build Signals
Build validates that callers match the declarations. Runtime signals include correct antenna selection on supported SROM configurations and no regressions on boards without antenna diversity.
