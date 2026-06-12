# Research: sources/linux/arch/powerpc/platforms/powermac/pfunc_base.c

## Purpose
This file binds basic PowerMac platform-function opcodes to concrete GPIO and MMIO handlers for discovered `mac-io` chips and the UniNorth bridge. It is the hardware-facing half of the PMF subsystem for simple register, delay, and interrupt-triggered operations.

## Important APIs and Data Structures
- GPIO handlers: `macio_do_gpio_irq_enable`, `macio_do_gpio_irq_disable`, `macio_do_gpio_write`, `macio_do_gpio_read`.
- MMIO handlers: `macio_do_write_reg32`, `macio_do_read_reg32`, `macio_do_write_reg8`, `macio_do_read_reg8`, plus mask/shift variants.
- Handler tables: `macio_gpio_handlers`, `macio_mmio_handlers`, `unin_mmio_handlers`.
- Installation entry points: `pmac_pfunc_base_install`, `macio_gpio_init_one`, `macio_mmio_init_one`, `uninorth_install_pfunc`.
- Power-management hooks: `pmac_pfunc_base_suspend` and `pmac_pfunc_base_resume`.

## Control Flow
`pmac_pfunc_base_install` runs as a machine arch initcall, guards against double init, then iterates discovered `macio_chips` to register MMIO and GPIO PMF handlers. GPIO installation finds the `gpio` child node, registers each GPIO child with offset-based driver data, and immediately executes any `PMF_FLAGS_ON_INIT` functions. MMIO registration attaches the chip or UniNorth bridge directly as driver data. At suspend/resume time, the file replays `PMF_FLAGS_ON_SLEEP` and `PMF_FLAGS_ON_WAKE` function lists for each registered controller.

## Dependencies
- Shared platform state from `feature.c`: `macio_chips`, `uninorth_node`, `uninorth_base`, and `feature_lock`.
- PMF core services from `asm/pmac_pfunc.h`.
- OF IRQ parsing and device-tree child enumeration.

## Integration Points
- `pfunc_core.c` invokes these handlers when parsing platform-function bytecode.
- `low_i2c.c` provides a parallel PMF backend for I2C-oriented functions; this file handles the simpler GPIO/MMIO subset.
- Suspend and resume paths in the wider PowerMac PM stack call the exported PMF replay helpers.

## Risks
- Register writes are serialized with the global `feature_lock`, so handler latency affects all feature users.
- GPIO offsets include a compatibility adjustment for old device trees (`offset < 0x50`), which is intentionally hard-coded.
- Comments explicitly note missing implementation for GPIO-specific sleep/wake functions and that some behavior is "fairly bogus" but sufficient.

## Test/Build Signals
- `machine_arch_initcall(powermac, pmac_pfunc_base_install)` is the main build-time integration hook.
- Runtime signals are successful PMF registration, execution of `on-init` hooks for GPIO/MMIO nodes, and correct suspend/resume replay.
- This file is tightly coupled to PMF bytecode support, so broken handler signatures surface quickly during PMF invocation.
