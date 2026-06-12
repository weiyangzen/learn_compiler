# Research: sources/linux/drivers/net/ipa/gsi_reg.h

## Purpose

This header defines the GSI register ids, field ids, hardware enum values, interrupt bits, command opcodes, error codes, and register-map API used by the GSI implementation. It is intentionally private to `gsi.c` and `gsi_reg.c`.

## Important APIs/Data Structures

- `enum gsi_reg_id` lists all GSI register descriptors known to the driver, including channel context, event context, doorbell, status, command, hardware parameter, interrupt, error-log, and scratch registers.
- Field-id enums define per-register fields such as channel protocol/direction/state, event ring state, QoS prefetch, command opcodes, hardware capabilities, interrupt masks, and error log fields.
- Hardware enum values include `enum gsi_channel_type`, `enum gsi_prefetch_mode`, `enum gsi_ch_cmd_opcode`, `enum gsi_evt_cmd_opcode`, `enum gsi_generic_cmd_opcode`, `enum gsi_irq_type_id`, `enum gsi_global_irq_id`, and error/result enums.
- External register tables `gsi_regs_v3_1` through `gsi_regs_v5_0` are declared here.
- APIs include `gsi_reg()`, `gsi_reg_init()`, and `gsi_reg_exit()`.

## Control Flow

No code executes from the header. It defines the symbolic contract used by `gsi.c` to encode/decode register fields, issue channel/event/generic commands, mask and clear interrupts, parse hardware capability registers, and interpret error logs. `gsi_reg.c` uses the register ids and versioned table declarations to validate and map register descriptors.

## Dependencies

The header includes Linux bit helpers and forward-declares `struct gsi` and `struct platform_device`. It depends on generic register descriptor machinery from `reg.h` via the implementation files, and on versioned register tables defined elsewhere in the IPA register data.

## Integration Points

`gsi.c` consumes nearly every enum in this header for hardware programming. `gsi_reg.c` maps IPA versions to the declared register tables. Platform data indirectly selects the active table through the IPA version. Error and result enums integrate with logging and command return paths in `gsi.c`.

## Risks

Register ids and field ids must match the versioned register-table definitions; a mismatch can encode writes into wrong bits. Some fields are version-gated, such as `CHTYPE_PROTOCOL_MSB`, `CH_ERINDEX`, `GENERIC_PARAMS`, `HW_PARAM_4`, and v5 event-count fields. Interrupt enum values are bit masks rather than dense indexes, so treating them as ordinary ordinals would be incorrect.

## Test/Build Signals

Compilation verifies enum names used by `gsi.c` and `gsi_reg.c` match the header. Probe-time register accesses are the practical validation signal: channel/event count discovery, channel allocation/start/stop commands, generic modem commands, and interrupt dispatch should complete without invalid register warnings or hardware error logs.
