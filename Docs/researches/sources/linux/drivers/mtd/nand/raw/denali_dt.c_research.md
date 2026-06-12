# Research: sources/linux/drivers/mtd/nand/raw/denali_dt.c

## Purpose

This file implements the Device Tree platform front end for the Denali NAND controller core. It maps DT resources, enables clocks, deasserts resets in the required order, supplies SoC-specific ECC/capability data, creates Denali chip objects from child nodes, and delegates common controller work to `denali.c`.

## Important APIs/Data Structures

- `struct denali_dt` embeds `struct denali_controller` and stores core, bus, and ECC clocks plus optional core/register resets.
- `struct denali_dt_data` holds per-compatible revision override, capability flags, OOB skip bytes, and ECC caps.
- Static ECC capability tables cover SocFPGA and Socionext UniPhier variants using `denali_calc_ecc_bytes`.
- `denali_nand_dt_ids` maps compatible strings to `denali_dt_data`.
- Lifecycle functions are `denali_dt_probe`, `denali_dt_chip_init`, and `denali_dt_remove`.

## Control Flow

Probe allocates `struct denali_dt`, obtains matched SoC data, copies revision/caps/OOB skip/ECC caps into the embedded controller, fetches the IRQ, maps named resources `denali_reg` and `nand_data`, enables `nand`, `nand_x`, and `ecc` clocks, obtains optional shared resets `nand` and `reg`, records clock rates, deasserts register reset before core reset, waits for hardware bootstrap, and calls `denali_init`. It then iterates over child nodes, and each child is converted into a `struct denali_chip` by reading all `reg` bank values and calling `denali_chip_init`.

Removal calls `denali_remove`, then asserts core and register resets.

## Dependencies

The file depends on platform devices, Device Tree matching and child iteration, named MMIO resources, clocks, reset controls, delays, raw NAND ECC cap helpers, and the shared Denali header/core.

## Integration Points

- Registers platform driver `denali-nand-dt` with compatible strings `altr,socfpga-denali-nand`, `socionext,uniphier-denali-nand-v5a`, and `socionext,uniphier-denali-nand-v5b`.
- Provides platform-specific capability flags such as hardware ECC fixup and 64-bit DMA to the common Denali core.
- Uses DT child `reg` properties as Denali bank selections and assigns the child node as the NAND flash node.
- Named resources and clocks must match the DT binding expected by this driver.

## Risks

- Reset ordering is explicitly required; deasserting core reset while register reset is asserted can make the controller unpredictable.
- Probe requires three clocks by name; missing `ecc`, `nand`, or `nand_x` clocks fail initialization.
- Child `reg` parsing trusts each value as a Denali bank and relies on `denali_chip_init` for range/duplicate checks.
- SoC data controls ECC strengths, OOB skip bytes, and revision overrides; incorrect compatible data can break OOB layout or timing behavior.

## Test/Build Signals

- Build coverage requires OF/platform, clock, reset, and Denali core support.
- Probe success requires matched compatible data, IRQ, named MMIO resources, enabled clocks, reset deassertion, bootstrap delay, `denali_init`, child chip initialization, NAND scan, and MTD registration.
- Removal should unregister all chips and assert both resets.
- DT validation should include resource names, clock names, reset names, and child `reg` values.
