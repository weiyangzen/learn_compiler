# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_tpc0_cfg_special_regs.h

## Purpose
Publishes a dense bank of special global registers for the TPC0 configuration block. The file is split into 32 `GLBL_PRIV_*` entries followed by 32 `GLBL_SEC_*` entries, which suggests a reserved or firmware-defined extension area with explicit privilege separation.

## Important APIs/Data Structures
The API is intentionally table-like rather than semantic: `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_PRIV_0..31` and `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_SEC_0..31`. The implied data structure is an indexed bank of opaque special-purpose slots. The header exports 81 address macros over the range `0x400BE80`-`0x400BFFC`; representative entries are `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_PRIV_0`, `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_PRIV_1`, `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_PRIV_2`, `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_PRIV_3`, `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_PRIV_4`, `mmDCORE0_TPC0_CFG_SPECIAL_GLBL_PRIV_5`.

## Control Flow
Consumers most likely select an index based on an out-of-band contract from hardware, firmware, or microcode documentation and then read or write the corresponding privileged or secure slot.

## Dependencies
Depends heavily on external documentation because the header itself does not explain the meaning of each slot. At code level it only requires ordinary MMIO access helpers.

## Integration Points
Integrates wherever the driver needs escape-hatch or vendor-private controls for the TPC0 configuration unit beyond the semantically named registers.

## Risks
The lack of semantic names is the main hazard. It is easy to write the wrong slot, confuse privileged and secure banks, or bake undocumented behavior into software.

## Test/Build Signals
Build signal is only successful inclusion. Runtime validation must come from feature-specific tests or debug dumps that confirm the intended slot is being touched.
