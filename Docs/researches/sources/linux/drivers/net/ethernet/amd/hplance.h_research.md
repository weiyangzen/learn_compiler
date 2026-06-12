# Research: sources/linux/drivers/net/ethernet/amd/hplance.h

## Purpose

This header defines HP300 DIO LANCE board register offsets, status bits, and memory layout constants. `hplance.c` uses it to reset the board, poll register-access acknowledgement, enable/disable board interrupts, locate LANCE registers, place the initialization block, and read the MAC address from NVRAM.

## Important APIs/Data Structures

- `HPLANCE_ID` and `HPLANCE_STATUS` identify DIO control/status registers.
- Status bits `LE_IE`, `LE_IR`, `LE_LOCK`, `LE_ACK`, and `LE_JAB` define interrupt enable/request, lock/acknowledge, and jabber-related board state.
- `HPLANCE_IDOFF`, `HPLANCE_REGOFF`, `HPLANCE_MEMOFF`, and `HPLANCE_NVRAMOFF` define board-relative offsets for ID, LANCE registers, initialization-block RAM, and NVRAM MAC storage.

## Control Flow

- The header has no executable flow. `hplance_init()` uses the offsets during board reset and MAC extraction, and the register callback functions use `HPLANCE_STATUS`/`LE_ACK` to wait until DIO register accesses are accepted.
- Open/close board-level interrupt flow is controlled by writing `LE_IE` or zero to `HPLANCE_STATUS`.

## Dependencies

- HP300 DIO hardware layout and the generic LANCE code's expectation for register offsets.
- Direct inclusion by `hplance.c`.

## Integration Points

- `HPLANCE_REGOFF` is combined with generic `LANCE_RAP` and `LANCE_RDP` offsets from `7990.h`.
- `HPLANCE_MEMOFF` becomes the CPU address of the generic LANCE initialization block.
- `HPLANCE_NVRAMOFF` supplies the MAC-address source, with each byte reconstructed from two nibbles stored in separate NVRAM bytes.

## Risks

- There are no timeout values around `LE_ACK` use in the implementation, so these constants participate in potentially unbounded polling.
- The NVRAM offset and nibble spacing are board-specific; any variation would produce an invalid MAC address.
- The status register combines interrupt and access-ack semantics, so writes must avoid disturbing unrelated board status unexpectedly.

## Test/Build Signals

- Build signal: `hplance.c` validates the constants with DIO/generic LANCE definitions.
- Runtime signal: successful MAC extraction and working register reads/writes through ACK polling demonstrate offset correctness.
- Interrupt signal: enabling `LE_IE` after generic open should allow LANCE interrupts to reach the driver.
