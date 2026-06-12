# Research: sources/linux/include/linux/regulator/mt6358-regulator.h

## Purpose
This header defines regulator IDs for MediaTek MT6358 and MT6366 PMIC variants.

## Important APIs/Data Structures
Two enums list MT6358 and MT6366 regulator IDs. They cover DRAM, core, PA, processor, GPU, modem, VS rails, SIM, vibrator, RF, IO, USB, camera, connectivity, SRAM, eFuse, auxiliary, memory card, audio, and variant-specific rails such as MT6366 `VM18`, `VMDDR`, and `VSRAM_CORE`. `MT6358_MAX_REGULATOR` and `MT6366_MAX_REGULATOR` map to their sentinels.

## Control Flow
There are no functions. Variant-specific provider code selects the matching enum/descriptor layout and registers the rails.

## Dependencies
The header is standalone and exports constants only.

## Integration Points
It integrates MT6358/MT6366 PMIC regulator descriptor tables with the regulator core and platform/DT matching.

## Risks
The two variants have similar but not identical ID lists. Reusing the wrong descriptor layout can misregister rails or skip variant-only supplies.

## Test/Build Signals
Build signals include MT6358/MT6366 driver compilation. Runtime signals include variant-specific regulator counts and correct mapping for processor/GPU/SRAM rails.
