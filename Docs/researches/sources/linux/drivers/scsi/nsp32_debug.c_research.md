# Research: sources/linux/drivers/scsi/nsp32_debug.c

## Purpose
`nsp32_debug.c` provides optional debug-only helpers for the NinjaSCSI-32Bi/UDE driver. It decodes SCSI command opcodes, command CDB fields, bus phases, AutoSCSI execution-phase bits, and selected hardware registers into kernel log output.

## Important APIs/Data Structures
- `group_0_commands`, `group_1_commands`, and `group_2_commands` map common SCSI opcode groups to readable names.
- `commands[]` uses sentinel casts for reserved, vendor, and no-text opcode groups.
- `print_opcodek()` and `print_commandk()` format command names and LBA/length fields for 6-, 10-, and 12-byte commands.
- `show_command()`, `show_busphase()`, `show_autophase()`, and `nsp32_print_register()` are the debug entry points used by `nsp32.c`.

## Control Flow
Debug output starts from driver calls such as `show_command(SCpnt)` or `show_autophase(auto_stat)`. The opcode path indexes the group table, handles sentinel groups, chooses command length through `COMMAND_SIZE()`, and prints decoded fields. The register path first checks `NSP32_DEBUG_MASK & NSP32_SPECIAL_PRINT_REGISTER`; if enabled, it reads normal and indexed registers and emits one snapshot line.

## Dependencies
This file depends on the macros and inline accessors provided by `nsp32.h` and `nsp32_io.h`, plus SCSI command definitions and `printk()`. It is expected to be included or compiled only in a context where `NSP32_DEBUG` and bus phase symbols are available.

## Integration Points
The main driver uses these helpers behind debug macros to avoid normal runtime overhead. The register snapshot integrates tightly with hardware register layout, using `nsp32_read*()` and `nsp32_index_read*()` to inspect current bus state, SG pointer, message registers, transfer counters, and interrupt state.

## Risks
- Debug helpers perform hardware reads that may have side effects on some registers; the print-register path is guarded but still sensitive.
- Sentinel values are stored as pointer casts in `commands[]`, which is legacy style and depends on not dereferencing those sentinel values.
- Output is synchronous `printk()` from potentially interrupt-adjacent paths, so enabling broad debug masks can affect timing.

## Test/Build Signals
Build coverage appears only when debug compilation is enabled. Runtime signals are readable command, phase, AutoSCSI, and register dumps in the kernel log without crashes or unexpected interrupt-state changes.
