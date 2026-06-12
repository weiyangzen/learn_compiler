# Research: sources/linux/arch/riscv/kernel/pi/cmdline_early.c

## Purpose
Parses the early command line from the device tree and config options in the pre-relocation environment, then derives early boot policy flags from it.

## Important APIs/Data Structures
- Static buffer `early_cmdline[COMMAND_LINE_SIZE]`.
- `get_early_cmdline(uintptr_t dtb_pa)`.
- Policy helpers `set_satp_mode_from_cmdline()` and `set_nokaslr_from_cmdline()`.
- Matchers `match_noXlvl()` and `match_nokaslr()`.

## Control Flow
The helper first tries to read `/chosen/bootargs` from the FDT unless `CONFIG_CMDLINE_FORCE` disables firmware arguments. It copies the firmware string when present, then conditionally appends `CONFIG_CMDLINE` according to `CONFIG_CMDLINE_EXTEND`, `CONFIG_CMDLINE_FORCE`, or the fallback case of missing firmware args. Later helpers scan the resulting buffer for `no4lvl`, `no5lvl`, or `nokaslr` and return the SATP mode override or KASLR-disable flag accordingly.

## Dependencies
Depends on early libfdt access, string helpers, `COMMAND_LINE_SIZE`, and SATP mode constants.

## Integration Points
Supplies early page-table policy and KASLR policy before the main kernel command-line machinery is fully available.

## Risks
- The shared static buffer means repeated calls rely on deterministic rebuilding or previous contents.
- String matching is simple substring search, so option spelling and interactions matter.

## Test/Build Signals
- Built into the early `pi` object set and controlled by kernel `CONFIG_CMDLINE_*` options.
