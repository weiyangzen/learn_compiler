# Research: sources/linux/arch/powerpc/sysdev/cpm_common.c

## Purpose
Hosts CPM-common initialization, optional early-debug UART output through CPM descriptors, and a reusable 32-bit GPIO-chip implementation shared by CPM2 and some 8xx ports.

## Important APIs/Data Structures
`cpm_init()` initializes CPM MURAM when a compatible CPM node exists. Under early debug, `udbg_init_cpm()` and `udbg_putc_cpm()` drive a CPM transmit descriptor directly. For GPIO support, `struct cpm2_gpio32_chip` wraps a `gpio_chip`, MMIO base, lock, and shadow data register. Exported interface: `cpm2_gpiochip_add32()`.

## Control Flow
`cpm_init()` runs at `subsys_initcall` time, scans for `fsl,cpm1` or `fsl,cpm2`, and initializes shared MURAM. Early-debug setup maps the descriptor/buffer addresses and installs `udbg_putc`. The GPIO path allocates a per-bank wrapper, maps the bank registers from OF, snapshots the data register for safe set/clear operations, and registers the chip with direction/get/set callbacks that hold a spinlock around shared register updates.

## Dependencies
Depends on OF scanning, CPM/MURAM helpers, `udbg`, MMU fixmap helpers for some 8xx mappings, GPIO subsystem APIs, and QE/CPM headers.

## Integration Points
Provides generic initialization for CPM subsystems, optional boot-time console output, and the GPIO backend called by `cpm_gpio.c` for compatible banks.

## Risks
The GPIO implementation relies on the shadowed `cpdata` register remaining authoritative; external writers to the same MMIO data register can desynchronize it. Early-debug code assumes descriptor layout/addressing is valid very early in boot and can corrupt state if configured incorrectly.

## Test/Build Signals
Build signals are gated by `CONFIG_CPM`, `CONFIG_CPM2`, `CONFIG_8xx_GPIO`, and `CONFIG_PPC_EARLY_DEBUG_CPM`. Runtime validation includes successful MURAM init, functional early serial output, and working gpiochip registration with correct direction/get/set behavior.
