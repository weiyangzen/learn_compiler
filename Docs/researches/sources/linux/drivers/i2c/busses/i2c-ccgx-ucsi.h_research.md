# Research: sources/linux/drivers/i2c/busses/i2c-ccgx-ucsi.h

## Purpose
This header declares the Cypress CCGx UCSI I2C-client instantiation helper used by other drivers. It is the public internal contract for `i2c-ccgx-ucsi.c`.

## Important APIs/Data Structures
- Forward declares `struct i2c_adapter`, `struct i2c_client`, and `struct software_node`.
- Declares `i2c_new_ccgx_ucsi(struct i2c_adapter *adapter, int irq, const struct software_node *swnode)`.
- Uses an include guard `__I2C_CCGX_UCSI_H_`.

## Control Flow
The header contains no executable flow. It lets callers compile against the exported helper while hiding I2C board-info construction inside the C file.

## Dependencies
The header avoids including full I2C or software-node definitions by using forward declarations, so consumers only need complete definitions in source files that dereference the returned client or software node.

## Integration Points
It is included by `i2c-ccgx-ucsi.c` and is intended for platform-specific drivers that need to instantiate a `ccgx-ucsi` I2C client.

## Risks
Any signature change must be synchronized with the exported implementation and all callers. The header does not provide stubs, so build configurations must either compile the implementation or avoid calling the symbol.

## Test/Build Signals
Build checks should cover consumers including this header without extra I2C includes, symbol export resolution, and module dependency correctness for callers of `i2c_new_ccgx_ucsi()`.
