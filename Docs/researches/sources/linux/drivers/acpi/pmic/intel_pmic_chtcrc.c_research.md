# Research: sources/linux/drivers/acpi/pmic/intel_pmic_chtcrc.c

## Purpose
Adds minimal Cherry Trail Crystal Cove PMIC opregion support, mainly to make shared MIPI PMIC sequence execution work even though full regulator/thermal documentation is unavailable.

## Important APIs/Data Structures
The file defines one small `intel_chtcrc_pmic_opregion_data` instance with only LPAT conversion and the generic PMIC I2C address set. `intel_chtcrc_pmic_opregion_probe()` is the only real function.

## Control Flow
At probe, the builtin platform driver fetches the parent `intel_soc_pmic` regmap and passes the minimal data table into `intel_pmic_install_opregion_handler()`. Because the power and thermal table counts are zero, the shared framework only installs the raw register opregion and enables the generic `intel_soc_pmic_exec_mipi_pmic_seq_element()` path via `pmic_i2c_address`.

## Dependencies
Depends on the shared Intel PMIC framework and the Intel SoC PMIC regmap provider. It intentionally avoids implementing detailed Cherry Trail regulator or thermal semantics.

## Integration Points
Serves as a compatibility shim for Cherry Trail systems that still need the PMIC accessible to other kernel users through the shared exported helper path.

## Risks
Functionality is intentionally incomplete; AML power or thermal opregions are not described here. If firmware depends on those richer opregions, this backend will not provide them.

## Test/Build Signals
The main signal is successful probe and working MIPI PMIC sequence execution on Cherry Trail hardware. Absence of power/thermal tables is expected, not an error.
