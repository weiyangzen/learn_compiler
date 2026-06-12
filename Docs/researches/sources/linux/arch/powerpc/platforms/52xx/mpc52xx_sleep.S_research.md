# Research: sources/linux/arch/powerpc/platforms/52xx/mpc52xx_sleep.S

## Purpose
This assembly file implements the low-level shared MPC52xx deep-sleep path used by `mpc52xx_pm.c`: entering self-refresh, toggling core sleep state, and providing a temporary interrupt handler to wake the CPU back into C code.

## Important APIs/Data Structures
It exports `mpc52xx_deep_sleep`, `mpc52xx_ds_sram`, `mpc52xx_ds_sram_size`, `mpc52xx_ds_cached`, and `mpc52xx_ds_cached_size`. These symbols let C code copy suspend stubs into SRAM and replace a cached IRQ vector temporarily.

## Control Flow
`mpc52xx_deep_sleep` enables interrupts, emulates a timer interrupt to synchronize wake handling, locks icache, and branches into the SRAM-resident `mpc52xx_ds_sram`. That SRAM code places SDRAM into self-refresh, disables the SDRAM clock, enters processor sleep by setting `MSR_POW`, then reenables clocks and exits self-refresh after wake. `mpc52xx_ds_cached` acts as the temporary wake IRQ handler, clearing the emulated interrupt, acknowledging wakeup in the interrupt controller, setting a completion flag, and returning with `rfi`.

## Dependencies
Depends on fixed register offsets within the IMMR, PowerPC sleep semantics, and the C-side suspend code that copies and activates these symbols.

## Integration Points
Called exclusively from `mpc52xx_pm.c`, which also uses the symbol sizes to copy the code into SRAM and over the interrupt vector area.

## Risks
The code depends on exact interrupt-controller offsets, cache state, and resume ordering. Any mismatch with the copied handler size or SRAM layout can corrupt wakeup flow.

## Test/Build Signals
Build signals are the exported labels and size symbols. Runtime validation is successful wake from standby without hanging in the wait loop or failing to restore SDRAM service.
