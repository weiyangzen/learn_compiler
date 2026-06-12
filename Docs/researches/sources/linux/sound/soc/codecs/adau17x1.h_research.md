# Research: sources/linux/sound/soc/codecs/adau17x1.h

## Purpose
Defines the shared private contract, chip IDs, clock IDs, exported functions, DAI ops, and common register/bit definitions for ADAU17x1-family codec drivers.

## Important APIs/Data Structures
Important enums include `adau17x1_type`, `adau17x1_pll`, `adau17x1_pll_src`, and `adau17x1_clk_src`. `struct adau` stores runtime state for clock source, PLL bytes, MCLK, DAI format, TDM slots, DSP bypass, master mode, regmap, and optional SigmaDSP instance. The header declares common add/probe/remove/resume/register helper APIs and `adau17x1_dai_ops`.

## Control Flow
No executable flow is present. The declarations support chip-specific drivers that allocate/register components through `adau17x1_probe()` and add common controls/routes during their component probe.

## Dependencies
Depends on Linux regmap, platform data definitions for micbias values, and local `sigmadsp.h`.

## Integration Points
Included by ADAU1761/ADAU1781 implementations and bus wrappers. The register constants are used in reg_defaults, readable/volatile callbacks, DAI ops, and DAPM definitions.

## Risks
Because this header exposes private state, changes to `struct adau` can affect all related codec implementations. Register constants encode shared assumptions across chips; chip-specific files must override readable/default behavior where registers differ.

## Test/Build Signals
Compilation of ADAU1761/ADAU1781 sources verifies enum/register compatibility. Runtime signals are indirect: DAI ops work only if state fields are initialized as this header expects.
