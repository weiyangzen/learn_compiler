# Research: sources/linux/include/soc/at91/sama7-sfrbu.h

## Purpose
Defines SAMA7 Special Function Register Backup Unit register offsets and bits for backup power switching and DDR power-state reporting/control.

## Important APIs/Data Structures
When `CONFIG_SOC_SAMA7` is enabled, the header defines `AT91_SFRBU_PSWBU`, its mandatory write key and control/state/source-selection bits, plus `AT91_FRBU_DDRPWR` and its DDR power mode state bit. There are no functions or structures.

## Control Flow
Power-management code writes the PSWBU key together with desired control bits to select or trigger backup power switching, and reads state bits to confirm power switch or DDR power mode state.

## Dependencies
Definitions are gated by `CONFIG_SOC_SAMA7`. Consumers must provide MMIO access and include any generic bit helpers they require elsewhere.

## Integration Points
Used by SAMA7 suspend/resume and backup-power code, often alongside DDR/UDDRC handling from `sama7-ddr.h`.

## Risks
Writes require the exact key value shifted into the register; missing it may silently fail or leave power state unchanged. Because definitions disappear without `CONFIG_SOC_SAMA7`, generic code must guard references appropriately. Power switching while DDR is active can be destructive.

## Test/Build Signals
Build signals include SAMA7-only users compiling with the config guard. Runtime signals include successful keyed writes, correct PSWBU state transitions, and DDR power state matching suspend/resume expectations.
