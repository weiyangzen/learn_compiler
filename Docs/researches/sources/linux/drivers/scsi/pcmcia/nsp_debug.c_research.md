# Research: sources/linux/drivers/scsi/pcmcia/nsp_debug.c

## Purpose
`nsp_debug.c` is the optional debug helper implementation for the 16-bit PCMCIA NinjaSCSI driver. It formats SCSI CDB opcodes, command LBA/length fields, current internal phase, bus phase, and message buffers for kernel log diagnostics.

## Important APIs/Data Structures
- Opcode-name arrays and `commands[]` mirror the 32-bit driver debug decoder.
- `print_opcodek()` and `print_commandk()` decode CDB bytes.
- `show_command()`, `show_phase()`, `show_busphase()`, and `show_message()` are debug hooks referenced by `nsp_cs.c` when `NSP_DEBUG` is set.

## Control Flow
Driver debug calls enter a show helper, which reads command-private or host-private state and emits `printk()` lines. `show_phase()` maps the stored phase enum to a string, while `show_message()` dumps the current `MsgBuffer` up to `MsgLen`.

## Dependencies
The file depends on phase enums, bus phase macros, `nsp_hw_data`, SCSI command definitions, `COMMAND_SIZE()`, and `printk()`. It is included from `nsp_cs.c` only under `NSP_DEBUG`.

## Integration Points
The functions are used to trace command submission, message phases, and interrupt decisions in the PCMCIA NinjaSCSI state machine. They rely on `nsp_cs.h` register/phase definitions and the command private state managed by `nsp_cs.c`.

## Risks
- The function references `nsp_scsi_pointer(SCpnt)`, while the main driver uses `nsp_priv(SCpnt)`; debug-only builds may depend on a compatibility macro not visible in this file.
- As with many debug paths, synchronous logging can perturb timing-sensitive SCSI handshakes.
- Opcode table sentinel casts are legacy and must not be dereferenced.

## Test/Build Signals
Normal builds without `NSP_DEBUG` do not compile this file. Debug build success and readable command/phase/message logs are the primary validation signals.
