# Research: sources/linux/arch/m68k/include/asm/irq.h

## Purpose
Defines the core interrupt namespace and architecture IRQ setup hooks for the m68k port.

## Important APIs/Data Structures
- Sets `NR_IRQS` according to platform family and defines autovector IRQ numbers `IRQ_AUTO_1` through `IRQ_AUTO_7`, plus `IRQ_SPURIOUS` and `IRQ_USER`.
- Declares startup/shutdown/controller helpers such as `m68k_irq_startup()`, `m68k_setup_auto_interrupt()`, `m68k_setup_irq_controller()`, `do_IRQ()`, and `irq_err_count`.

## Control Flow
- Compile-time configuration decides the global IRQ space size and whether advanced vector helpers are exposed.
- Runtime flow enters through `do_IRQ()`, with platform code expected to register controller and autovector handlers using the declared setup functions.

## Dependencies
- Includes `linux/atomic.h` and `linux/linkage.h`.
- Conditioned by many platform and CPU config symbols, including `CONFIG_COLDFIRE`, `CONFIG_M68020`, `CONFIG_MAC`, `CONFIG_Q40`, and others.

## Integration Points
- Consumed by generic IRQ core code, platform interrupt controllers, and machine-specific interrupt setup files.
- Mac-specific interrupt numbering in `macints.h` and many ColdFire SIM headers are built on top of this contract.

## Risks
- `NR_IRQS` must stay in sync with the largest platform IRQ map; undersizing would corrupt irqdesc allocation.
- Different CPU classes expose different helper sets, so mixed assumptions between classic 68k and ColdFire code are risky.

## Test/Build Signals
- Build signal is successful irqdesc allocation and controller registration across all configured m68k subarchitectures.
- Runtime validation includes autovector delivery, spurious interrupt accounting, and correct IRQ canonicalization behavior.
