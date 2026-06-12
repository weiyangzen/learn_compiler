# Research: sources/linux/drivers/clk/starfive/clk-starfive-jh7110-stg.c

## Purpose
This file implements the JH7110 System-Top-Group clock controller, covering HIFI4, USB, PCIe, security, matrix, E24, and DMA clocks that live in the STG domain.

## Important APIs/Data Structures
The clock graph is described by `jh7110_stgclk_data[]`. Runtime registration uses `struct jh71x0_clk_priv` and shared JH71X0 helper ops. Reset export is delegated to `jh7110_reset_controller_register()`.

## Control Flow
Probe allocates the private state, maps the register block, iterates over all local clock descriptors, resolves each parent either to another local clock or one of the eight external firmware names, registers each hardware clock, installs an OF provider, and registers the `rst-stg` auxiliary reset device with ID 2.

## Dependencies
It depends on the common JH71X0 helper layer, the JH7110 top-level helper header, the JH7110 CRG binding header, and generic platform/clock APIs.

## Integration Points
The file binds to `starfive,jh7110-stgcrg`. It exports clocks for other blocks through the onecell provider and couples the same MMIO region to the reset subsystem through the auxiliary device.

## Risks
Many STG clocks are marked `CLK_IS_CRITICAL`, especially matrix-group paths, so registration mistakes can have system-wide impact. The external-parent array is positional, which makes the mapping fragile if IDs change without synchronized table updates.

## Test/Build Signals
Useful signals are successful module probe, correct provider registration, expected critical-clock retention, and visibility of the `rst-stg` auxiliary device after probe.
