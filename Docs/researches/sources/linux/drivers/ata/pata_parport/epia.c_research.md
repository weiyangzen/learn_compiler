# Research: sources/linux/drivers/ata/pata_parport/epia.c
## Purpose
This backend supports the older Shuttle EPIA parallel ATA adapter that predates EPAT. It retains several protocol-specific details, including special handling for an opaque block-length control register.

## Important APIs/Data Structures
The central object is `struct pi_protocol epia`, supported by `epia_read_regr()`, `epia_write_regr()`, `epia_read_block()`, `epia_write_block()`, `epia_connect()`, `epia_disconnect()`, `epia_test_proto()`, and `epia_log_adapter()`. The local `WR/RR` helpers simplify repeated access to the adapter's taskfile window.

## Control Flow
Connection saves the host port state, pushes the adapter through a specific wakeup sequence, and optionally enables EPP handling for the higher modes. Reads and writes then choose among six transport styles, with register `0x84` acting as a mode-dependent size control for some block operations; `epia_test_proto()` validates both register echo and a fixed 512-byte pattern before accepting the hardware.

## Dependencies
The file depends on the generic `pata_parport` header, raw I/O macros, and the core's protocol registration path. It also relies on the core to serialize connect/test/disconnect activity around the parport claim.

## Integration Points
Registration is via `module_pata_parport_driver(epia)`, and the mode metadata tells the core that EPP access starts at mode 3. Once attached, the backend is consumed exclusively through the shared PIO-only libata bridge in `pata_parport.c`.

## Risks
The comments explicitly note that the purpose of register `0x84` is not fully understood, which makes the short-write and long-read special cases especially fragile. The code also uses different addressing transforms per mode, so any refactor that assumes a single register map would be unsafe.

## Test/Build Signals
`epia_test_proto()` emits debug counters for register and block-pattern validation, and `epia_log_adapter()` reports the selected transfer mode. Build-time behavior is uncomplicated as long as the `PATA_PARPORT_EPIA` symbol includes this object.
