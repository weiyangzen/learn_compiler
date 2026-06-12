# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v5.h

## Purpose
`s5p_mfc_cmd_v5.h` declares the factory for the MFC v5 firmware command table.

## Important APIs/Data Structures
The only exported symbol is `const struct s5p_mfc_hw_cmds *s5p_mfc_init_hw_cmds_v5(void)`, returning the static v5 command callback table implemented in `s5p_mfc_cmd_v5.c`.

## Control Flow
There is no local flow. `s5p_mfc_cmd.c` calls this function when the hardware variant is older than v6, then stores the returned table in `dev->mfc_cmds`.

## Dependencies
It includes `s5p_mfc_common.h`, which provides shared structure declarations and includes the command table type indirectly through the include graph used by command code.

## Integration Points
The header links the generic command selector to the v5 backend implementation. The returned table is later used by firmware initialization and instance lifecycle code.

## Risks
The closing include-guard comment says `S5P_MFC_CMD_H_` rather than `S5P_MFC_CMD_V5_H_`, which is only a readability issue. Any change to the factory name requires synchronized updates in `s5p_mfc_cmd.c`.

## Test/Build Signals
The signal is link-time availability of `s5p_mfc_init_hw_cmds_v5()` and successful non-v6-plus command initialization.
