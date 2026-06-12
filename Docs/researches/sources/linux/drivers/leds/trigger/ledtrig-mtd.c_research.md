# Research: sources/linux/drivers/leds/trigger/ledtrig-mtd.c

## Purpose
This trigger provides LED pulses for MTD/NAND/NOR storage activity.

## Important APIs/Data Structures
It defines two triggers with `DEFINE_LED_TRIGGER()`: `ledtrig_mtd` and `ledtrig_nand`. The exported API is `ledtrig_mtd_activity()`.

## Control Flow
Init registers both triggers at device init time. Each call to `ledtrig_mtd_activity()` pulses both the generic MTD trigger and the NAND-compatible trigger.

## Dependencies
The file depends on LED trigger APIs and is configured behind the MTD subsystem.

## Integration Points
MTD code can call `ledtrig_mtd_activity()` to signal flash activity. LEDs can be configured to use `mtd` or `nand-disk` style triggers.

## Risks
The trigger is global and does not identify individual MTD devices or operation type. It only emits activity pulses, not persistent busy state.

## Test/Build Signals
Build requires `CONFIG_LEDS_TRIGGER_MTD`. Runtime signals include registered MTD/NAND trigger names and LED pulses during MTD activity.
