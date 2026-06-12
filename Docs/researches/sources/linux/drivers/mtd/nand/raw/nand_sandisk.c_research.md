# Research: sources/linux/drivers/mtd/nand/raw/nand_sandisk.c

## Purpose

`nand_sandisk.c` contains a narrow SanDisk manufacturer hook for interface-timing selection. It recognizes SDTNQGAMA model prefixes and forces their SDR timing negotiation to start from ONFI mode 0 before choosing the best controller-supported timings.

## Important APIs/Data Structures

- `sdtnqgama_choose_interface_config()` fills an SDR interface config with ONFI mode 0 and calls `nand_choose_best_sdr_timings()`.
- `sandisk_nand_init()` installs the chooser for matching model names.
- `sandisk_nand_manuf_ops` exports the init hook.

## Control Flow

During SanDisk manufacturer initialization, the code compares `chip->parameters.model` against the `"SDTNQGAMA"` prefix. If it matches, it assigns `chip->ops.choose_interface_config` to `sdtnqgama_choose_interface_config()`. Later, when the raw NAND core asks the chip to choose an interface configuration, the callback fills an SDR config from ONFI timing mode 0 and lets the generic timing chooser negotiate the best supported SDR timings with the controller.

## Dependencies

The file depends on `internals.h`, ONFI timing helpers, and the raw NAND interface-configuration negotiation path. It uses `onfi_fill_interface_config()` and `nand_choose_best_sdr_timings()`.

## Integration Points

The hook integrates through the raw NAND manufacturer table. It affects only devices whose model string was populated before manufacturer init, normally by ONFI detection. Controller setup-interface support determines the final timing mode selected from the generated starting config.

## Risks

The model match is prefix-based and assumes `chip->parameters.model` is valid. A missing model string or future model with the same prefix but different timing constraints could cause an incorrect timing cap. The file does not provide a detect hook, so all geometry and feature discovery must already be correct before this init hook runs.

## Test/Build Signals

Build signal is successful compilation of `sandisk_nand_manuf_ops`. Runtime signal is `chip->ops.choose_interface_config` being installed for SDTNQGAMA devices, followed by successful interface setup and stable reads/writes using the selected SDR timings.
