# Research: sources/linux/arch/powerpc/platforms/microwatt/smp.c

## Purpose
Implements Microwatt secondary-CPU bring-up on SMP systems. It bridges generic XICS SMP behavior with Microwatt-specific SYSCON register control and startup stubs.

## Important APIs/Data Structures
Defines `microwatt_smp_probe()`, `microwatt_smp_setup_cpu()`, `microwatt_init_smp()`, and the local `microwatt_smp_ops` table. The fixed SYSCON constants identify the register block and CPU control register used to release secondaries.

## Control Flow
`microwatt_init_smp()` early-remaps the SYSCON block, reads the CPU count, installs `smp_ops` if more than one CPU exists, writes a two-instruction trampoline at `KERNELBASE`, enables all CPUs via `SYSCON_CPU_CTRL`, and waits for `__secondary_hold_acknowledge`. Per-CPU setup later delegates non-boot CPUs to `xics_setup_cpu()`.

## Dependencies
Depends on XICS SMP helpers, early ioremap, PowerPC opcode macros, and the conventional `__secondary_hold` entry path. The implementation is tightly bound to Microwatt’s SYSCON hardware.

## Integration Points
Called from `microwatt_probe()` in `setup.c` to enable other CPUs before the normal SMP framework proceeds. It forms the Microwatt-specific layer underneath otherwise generic PowerPC SMP startup.

## Risks
Writing instructions directly at `KERNELBASE` and hardcoding SYSCON addresses makes this extremely platform-sensitive. If the CPU count field, control bits, or startup vector expectations change, secondary bring-up can fail silently or hang in the wait loop.

## Test/Build Signals
Build signal is compilation only under `CONFIG_SMP`. Runtime signal is detection of multiple CPUs, acknowledgement from `__secondary_hold`, and successful interrupt-ready setup on non-boot CPUs through XICS.
