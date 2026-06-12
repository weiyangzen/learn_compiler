# Research: sources/linux/drivers/ata/pata_parport/fit2.c
## Purpose
This file supports the older Fidelity International Technology TD-2000 style parallel ATA adapter. The implementation is intentionally narrow because the hardware appears to support only a 4-bit transfer mode.

## Important APIs/Data Structures
The main protocol surface is `struct pi_protocol fit2`, with `fit2_write_regr()`, `fit2_read_regr()`, `fit2_read_block()`, `fit2_write_block()`, `fit2_connect()`, `fit2_disconnect()`, and `fit2_log_adapter()`. The `j44()` helper reconstructs bytes from the nibble-oriented read path.

## Control Flow
The core connects the adapter by saving port state and asserting a fixed control value. After that, every ATA taskfile or data transfer is translated into a 4-bit handshake sequence; because the hardware does not appear to support the control-register bank, `fit2_write_regr()` discards control writes and `fit2_read_regr()` aliases altstatus to status.

## Dependencies
The backend depends on the `pata_parport` protocol contract and the raw parallel-port helper macros. It does not supply any explicit probe or self-test logic, so the generic core echo test is the only automatic validation available.

## Integration Points
`module_pata_parport_driver(fit2)` makes the backend available to the core, and `max_mode = 1` advertises that there is only one usable transfer style. The core then uses it as a standard PIO-only ATA transport if generic probing succeeds.

## Risks
The file explicitly states that IDE reset will not work correctly on these devices because the adapter does not appear to expose real control registers. That limitation makes recovery from protocol or media errors weaker than on the other backends and should be treated as a functional constraint, not just a missing optimization.

## Test/Build Signals
The attachment log only reports the adapter type and delay, which matches how little dynamic capability detection exists in this backend. Build integration is otherwise a direct Kbuild-to-registration path with no module parameters or custom init logic.
