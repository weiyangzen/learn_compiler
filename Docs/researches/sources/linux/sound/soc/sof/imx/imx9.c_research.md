# Research: sources/linux/sound/soc/sof/imx/imx9.c

## Purpose
Implements i.MX9/i.MX95 SOF platform descriptor, SCMI LMM core control, DAI definition, machine match, and OF driver registration.

## Important APIs/Data Structures
Defines `imx95_dai[]`, `sof_imx9_ops`, `imx95_chip_ops`, `imx95_memory_regions`, `imx95_chip_info`, `sof_imx9_machs`, and `sof_of_imx9_ids`.

## Control Flow
Ops init copies common i.MX ops and installs i.MX95 DAI data. Chip probe reads the SRAM resource and programs the M7 reset vector via `scmi_imx_lmm_reset_vector_set()`. Core kick boots the M7 through SCMI LMM; shutdown forces SCMI LMM shutdown. Platform probe/remove is delegated to SOF OF helpers.

## Dependencies
Depends on i.MX firmware SCMI LMM APIs, SOF OF support, common i.MX helper code, and devicetree SRAM resources.

## Integration Points
The OF compatible `fsl,imx95-cm7-sof` maps to the generated i.MX95 SOF descriptor; board compatible selects the WM8962 topology.

## Risks
The reset vector is derived from the SRAM resource start, so DT resource correctness is critical. Unlike i.MX8, panic-code support is not set in `ipc_info`.

## Test/Build Signals
Runtime proof is successful SCMI reset-vector programming, M7 boot, and registration of the `sai3` DAI.
