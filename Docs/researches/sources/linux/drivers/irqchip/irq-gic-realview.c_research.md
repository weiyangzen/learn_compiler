# Research: sources/linux/drivers/irqchip/irq-gic-realview.c

## Purpose
`irq-gic-realview.c` provides ARM RealView-specific setup before delegating to the standard GIC driver. It programs the platform syscon PLD interrupt mode so the PB11MPCore/EB GIC operates in the expected new no-DCC mode.

## Important APIs/Data Structures
- `syscon_pldset_of_match[]` maps RealView syscon compatibles to the correct PLD control register offset.
- `realview_gic_of_init()` performs syscon setup and then calls `gic_of_init()`.
- Register constants describe lock and PLD interrupt-mode bit fields.

## Control Flow
During irqchip init, the driver finds a matching syscon node, resolves it to a regmap, unlocks the system controller, updates the PLD interrupt mode bits to new no-DCC mode, locks the syscon again, logs the setup, and invokes the generic GIC OF init path.

## Dependencies
The file depends on OF matching, syscon/regmap access, bit operations, irqchip declaration, and public ARM GIC initialization.

## Integration Points
Compatible strings `arm,tc11mp-gic` and `arm,eb11mp-gic` select this wrapper. The wrapper integrates board-level syscon configuration with the common GIC driver.

## Risks
Failure to find or map the syscon aborts GIC setup for these platforms. Register offset selection depends on exact syscon compatible strings. The syscon unlock/update/lock sequence must be preserved.

## Test/Build Signals
Runtime signals include the RealView setup log and subsequent successful GIC initialization. Hardware validation is interrupt delivery without legacy DCC routing issues.
