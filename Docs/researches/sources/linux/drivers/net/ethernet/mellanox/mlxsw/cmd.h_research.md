# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/cmd.h

## Purpose
`mlxsw/cmd.h` defines the mlxsw firmware command interface. It provides mailbox allocation helpers, command execution wrappers, opcode/status names, and a large set of inline command builders plus mailbox field accessors for firmware initialization, resource queries, profile configuration, queue/CQ/EQ management, and register access.

## Important APIs And Data Structures
- Mailbox helpers: `mlxsw_cmd_mbox_alloc()`, `mlxsw_cmd_mbox_free()`, and `mlxsw_cmd_mbox_zero()` manage 4 KB command mailboxes.
- Core execution API: `mlxsw_cmd_exec()` plus wrappers `mlxsw_cmd_exec_in()`, `mlxsw_cmd_exec_out()`, and `mlxsw_cmd_exec_none()`.
- `enum mlxsw_cmd_opcode` and `enum mlxsw_cmd_status` define command IDs and firmware status codes, with string conversion helpers.
- Inline command helpers include query firmware, board info, async queue capabilities, map/unmap firmware area, query resources, configure profile, access registers, transition DQs/CQs/EQs between software/hardware/error states, and query queue objects.
- `MLXSW_ITEM*` macros define typed mailbox fields for each command layout.

## Control Flow
Callers allocate or reuse a mailbox, populate fields with generated item setters, and invoke an inline command helper. The helper passes opcode, modifiers, input/output flags, and mailbox buffers to `mlxsw_cmd_exec()`. For output commands, callers then read fields from the mailbox using generated getters. Queue transition helpers share internal wrappers that vary opcode modifier for SDQ/RDQ and state transitions.

The header also documents firmware command payload layouts next to each accessor block, making mailbox offsets and bitfields explicit for later source users.

## Dependencies
- `item.h` provides `MLXSW_ITEM32`, `MLXSW_ITEM64`, indexed items, and buffer accessors.
- The implementation of `mlxsw_cmd_exec()` is provided by mlxsw core/transport code outside this header.
- Kernel allocation, zeroing, and endian/bitfield semantics are embedded through the item macros and command users.

## Integration Points
- mlxsw core initialization uses query firmware, board info, map firmware area, resource query, and profile configuration commands.
- PCI/I2C transports implement or route `mlxsw_cmd_exec()` to hardware.
- Queue setup code uses SW2HW/HW2SW/query helpers for DQs, CQs, and EQs.
- Register access helpers bridge high-level register definitions to the command mailbox path.

## Risks
- Mailbox offsets and field widths must match firmware ABI exactly; mistakes break device initialization or queue setup.
- Header-only inline command builders spread ABI assumptions across many users, so changing a command layout has broad impact.
- Opcode/status string helpers must stay synchronized with enum values for useful diagnostics.
- Allocated mailboxes are 4 KB; commands with indexed arrays must respect mailbox capacity limits such as map-FA and query-resource entry counts.

## Test/Build Signals
- Build coverage comes from all mlxsw configurations that include command helpers.
- Runtime signals include firmware query success, board info retrieval, resource enumeration, profile set success, queue state transitions, and register access working during probe.
- Negative testing should cover firmware status errors, command timeout/failure paths, and malformed profile/resource assumptions.
