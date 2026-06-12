# Research: sources/linux/drivers/reset/reset-uniphier-glue.c

## Purpose
Provides UniPhier glue-layer reset control for USB3 and AHCI blocks while also enabling required clocks and deasserting upstream shared resets.

## Important APIs/Data Structures
`struct uniphier_glue_reset_soc_data` lists clock and reset names per SoC block. `struct uniphier_glue_reset_priv` stores clock bulk data, reset bulk data, embedded `reset_simple_data`, and match data.

## Control Flow
Probe maps the MMIO reset register, gets and enables the configured clocks, registers a devm cleanup action to disable them, obtains shared deasserted upstream resets, initializes reset-simple state as active-low, and registers a reset controller whose reset count is derived from resource size.

## Dependencies
Depends on clock bulk APIs, reset bulk APIs, platform MMIO, reset-simple operations, OF match data, and reset-controller core.

## Integration Points
Compatible strings cover UniPhier Pro4/Pro5/PXs2/LD20/PXs3/NX1 USB3 reset and Pro4/PXs2/PXs3 AHCI reset blocks. The driver shares `reset_simple_ops` with the generic simple reset implementation.

## Risks
Only two clocks and two upstream resets are supported by fixed array sizes. Match data must accurately name the upstream resources or probe fails before reset registration.

## Test/Build Signals
Build requires clock, reset, and reset-simple APIs. Runtime signals are successful clock enable, shared reset deassertion, and active-low bit behavior in the glue register.
