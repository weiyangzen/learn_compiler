# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_cmd_v6.h

## Purpose
`s5p_mfc_cmd_v6.h` declares the factory for the v6-plus MFC firmware command table.

## Important APIs/Data Structures
The only exported symbol is `const struct s5p_mfc_hw_cmds *s5p_mfc_init_hw_cmds_v6(void)`, implemented by `s5p_mfc_cmd_v6.c`.

## Control Flow
There is no executable code in the header. `s5p_mfc_cmd.c` calls the factory for every `IS_MFCV6_PLUS(dev)` variant and stores the returned vtable on the device.

## Dependencies
It includes `s5p_mfc_common.h` for shared MFC declarations and the include graph used by command code.

## Integration Points
It connects the generic command selector to the v6-plus backend implementation used by firmware lifecycle and instance lifecycle code.

## Risks
The closing include-guard comment uses `S5P_MFC_CMD_H_` instead of `S5P_MFC_CMD_V6_H_`, a maintainability issue only. The header exposes no generation split beyond v6, so adding a divergent v10/v12 command protocol would need a new factory and selector branch.

## Test/Build Signals
The main signal is link-time availability of `s5p_mfc_init_hw_cmds_v6()` and successful command-table installation during v6-plus probe.
