# Research: sources/linux/drivers/i2c/busses/i2c-ccgx-ucsi.c

## Purpose
This file is a helper module that instantiates an I2C client for a Cypress CCGx UCSI Type-C controller on an existing adapter. It does not implement a bus controller; it creates the downstream `ccgx-ucsi` client device with fixed address and caller-provided IRQ/software node.

## Important APIs/Data Structures
- Exports `i2c_new_ccgx_ucsi()` with `EXPORT_SYMBOL_GPL`.
- Uses a local `struct i2c_board_info` initialized with type `"ccgx-ucsi"`, address `0x08`, IRQ, and optional software node.

## Control Flow
The exported function zero-initializes board info, copies the client type string, sets the fixed address, IRQ, and software node, then calls `i2c_new_client_device()` on the provided adapter and returns the resulting `struct i2c_client *`.

## Dependencies
The file depends on the Linux I2C core, module/export support, string helpers, and its companion header `i2c-ccgx-ucsi.h`.

## Integration Points
Other drivers can include the header and call this helper when they discover a CCGx controller behind an adapter. The created client is expected to bind to the `ccgx-ucsi` I2C device driver elsewhere in the kernel.

## Risks
The address is fixed at `0x08`, so the helper is only valid for platforms wired that way. Lifetime and error handling belong to the caller through the returned client pointer. No adapter capability checks are performed here.

## Test/Build Signals
Build should verify the exported symbol and header declaration match. Runtime validation should instantiate against a test adapter, verify the client type/address/IRQ/software-node fields, and ensure callers unregister the returned client on teardown.
