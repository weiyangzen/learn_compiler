# Research: sources/linux/include/memory/renesas-rpc-if.h

## Purpose
This header defines the Renesas RPC-IF core interface for SPI/HyperFlash-style memory transactions and direct-map access. It describes a generic operation format for command, address, dummy, option, and data phases across R-Car/RZ RPC-IF and XSPI variants.

## Important APIs and Data Structures
`enum rpcif_data_dir` identifies no-data, input, and output transfers. `struct rpcif_op` describes each bus phase, including bus width, opcode, DDR mode, address bytes/value, dummy cycles, option bytes/value, and data buffer/direction. `enum rpcif_type` lists supported controller families. `struct rpcif` stores device, direct-map window, size, and XSPI mode. Public APIs include `rpcif_sw_init()`, `rpcif_hw_init()`, `rpcif_prepare()`, `rpcif_manual_xfer()`, `rpcif_dirmap_read()`, and `xspi_dirmap_write()`.

## Control Flow
A controller user initializes software state with `rpcif_sw_init()`, initializes hardware with flash-type information, prepares an operation with offsets and lengths, then executes a manual transfer or direct-map read/write. The operation descriptor determines how the controller emits command/address/dummy/option phases and whether data moves into or out of the supplied buffer.

## Dependencies
The header depends on runtime PM and kernel type definitions. It uses `struct device` as the handle for controller state and MMIO resources managed by the implementation.

## Integration Points
It integrates Renesas memory-controller core code with flash/memory protocol drivers. Direct-map helpers connect MTD/SPI memory style reads and XSPI writes to controller-specific mapped windows, while manual transfer handles command transactions that do not fit direct-map access.

## Risks
Operation descriptors must match the target memory protocol exactly; wrong bus width, DDR flag, byte count, or direction can corrupt commands or data. Direct-map access requires valid offsets and lengths within the mapped window. Runtime PM ordering is important because callers use `struct device` as the state anchor.

## Test and Build Signals
Build coverage requires Renesas RPC-IF support and relevant memory consumers. Runtime signals include successful hardware initialization per `rpcif_type`, correct JEDEC/read-id style manual transfers, direct-map reads over boundary sizes, XSPI direct-map writes where supported, and no PM imbalance across repeated transfers.
