# Research: sources/linux/drivers/net/ethernet/huawei/hinic/hinic_debugfs.h

## Purpose
`hinic_debugfs.h` declares the HiNIC debugfs interface and defines firmware table structures used to expose function configuration fields.

## Important APIs/data structures
The header defines table constants `TBL_ID_FUNC_CFG_SM_NODE`, `TBL_ID_FUNC_CFG_SM_INST`, and `HINIC_FUNCTION_CONFIGURE_TABLE_SIZE`. `struct hinic_cmd_lt_rd` describes the management command payload for reading a line table entry. `struct tag_sml_funcfg_tbl` maps selected function configuration fields such as validity, RX mode, MTU, RQ depth, and queue number. It declares all SQ/RQ/function-table debugfs add/remove/init/uninit functions plus global debugfs root registration.

## Control flow
The header has no runtime control flow. It provides declarations used by debugfs implementation and other driver code that creates or removes debug entries during device and queue lifetime transitions.

## Dependencies
It includes `hinic_dev.h` for `struct hinic_dev`, queue types, and debug private state. The function table layout depends on firmware management command contracts.

## Integration points
`hinic_debugfs.c` implements these declarations, while main driver and queue code can call them to wire debugfs entries into device setup and teardown. The table structures integrate with `hinic_port_msg_cmd()` calls for firmware table reads.

## Risks
Bitfield layout in `struct tag_sml_funcfg_tbl` must match firmware-provided data. C bitfield ordering can be sensitive to compiler and endian assumptions, so these fields should only be changed with hardware contract awareness. Declaration drift from implementation would cause build or link failures.

## Test/build signals
Successful compilation validates the declarations against users. Runtime debugfs reads of function table fields validate that `hinic_cmd_lt_rd` and `tag_sml_funcfg_tbl` match firmware response format.
