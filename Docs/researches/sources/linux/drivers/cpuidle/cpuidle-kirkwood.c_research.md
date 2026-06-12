# Research: sources/linux/drivers/cpuidle/cpuidle-kirkwood.c

## Purpose
This Marvell Kirkwood cpuidle driver exposes WFI plus a deeper DDR self-refresh state implemented by writing to a DDR operation register before idling the CPU.

## Important APIs/Data Structures
- `ddr_operation_base` stores the mapped MMIO register block.
- `kirkwood_enter_idle()` writes `0x7` to the DDR operation register and then executes `cpu_do_idle()`.
- `kirkwood_idle_driver` defines the WFI and `DDR SR` states.

## Control Flow
- Probe maps the MMIO resource and registers the static cpuidle driver.
- Remove unregisters the driver.
- When state 1 is selected, the driver requests DDR self-refresh and then enters CPU idle.

## Dependencies
- Generic cpuidle framework.
- ARM cpuidle helper macro for state 0.
- Platform MMIO resource wiring.

## Integration Points
- Enabled by `CONFIG_ARM_KIRKWOOD_CPUIDLE`.
- Uses a standard platform driver lifecycle rather than DT idle-state parsing.

## Risks
- The deeper state is hard-coded to one register write and assumes the platform glue exposes the correct MMIO resource.
- If the DDR self-refresh side effects differ across SoCs, this minimal implementation has little room for validation.

## Test/Build Signals
- Build signal is inclusion of `cpuidle-kirkwood.o`.
- Runtime validation should confirm both driver registration and actual DDR self-refresh behavior under idle residency.
