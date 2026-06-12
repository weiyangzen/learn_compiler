# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_ctrl_special_regs.h

## Purpose
Publishes the special global register tables for the VDEC0 control block. Like the TPC special-register header, it is split into a 32-entry privileged bank and a 32-entry secure bank with generic indexed names.

## Important APIs/Data Structures
The API is purely table-based: `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_PRIV_0..31` and `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_SEC_0..31`. There are no self-describing field names, so the indexed bank itself is the key data structure. The header exports 81 address macros over the range `0x41E4E80`-`0x41E4FFC`; representative entries are `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_PRIV_0`, `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_PRIV_1`, `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_PRIV_2`, `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_PRIV_3`, `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_PRIV_4`, `mmDCORE0_VDEC0_CTRL_SPECIAL_GLBL_PRIV_5`.

## Control Flow
Consumers must choose an index using an external contract, then read or write the selected privileged or secure slot. The header stabilizes addresses but does not explain semantics.

## Dependencies
Depends on external design or firmware documentation for meaning. At compile time it only relies on ordinary inclusion and MMIO helpers.

## Integration Points
Integrates as an extension or escape-hatch area for VDEC control logic when the named bridge-control registers are insufficient.

## Risks
Generic slot naming creates review risk: wrong-slot access is easy to introduce and difficult to audit, especially if privileged and secure banks are confused.

## Test/Build Signals
Build signal is weak. Runtime verification must be feature-specific and tied to the slots that a particular firmware or driver flow actually uses.
