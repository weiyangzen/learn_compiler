# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn302.c

## Purpose
`dmub_dcn302.c` materializes the common DMUB register table for DCN 3.0.2/Dimgrey Cavefish hardware. It is a register-mapping implementation with no additional runtime hardware functions.

## Important APIs/Data Structures
The only exported object is `dmub_srv_dcn302_regs`, a `struct dmub_srv_common_regs` generated from the common DMUB register and field macro lists.

## Control Flow
No runtime control flow is implemented. The file repeatedly redefines `DMUB_SR` and `DMUB_SF` to build offset, mask, and shift initializers from the selected DCN 3.0.0 register headers.

## Dependencies
The file includes `../dmub_srv.h`, `dmub_reg.h`, `dmub_dcn302.h`, `dimgrey_cavefish_ip_offset.h`, `dcn/dcn_3_0_0_offset.h`, and `dcn/dcn_3_0_0_sh_mask.h`. Its base macro is `DCN_BASE__INST0_SEG##seg`.

## Integration Points
The DMUB service can bind this table to DCN302 hardware and use common DCN20-style function implementations. The table provides register offsets and fields for reset, mailbox, GPINT, and diagnostics implemented elsewhere.

## Risks
DCN302 shares DCN 3.0.0 register headers in this file, so any hardware-specific delta not represented by those headers would be invisible here. Macro-generated table initialization can silently encode wrong addresses if the wrong IP offset header is paired with the DCN register set.

## Test/Build Signals
Compilation confirms that common register and field names resolve for the chosen DCN302 headers. Runtime smoke signals include successful firmware boot, mailbox pointer reads/writes, and GPINT responses when this table is selected.
