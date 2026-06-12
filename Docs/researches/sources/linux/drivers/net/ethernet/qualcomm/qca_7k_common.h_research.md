# Research: sources/linux/drivers/net/ethernet/qualcomm/qca_7k_common.h

## Purpose
This header defines the shared QCA7K serial framing contract: frame size limits, header/footer lengths, FSM states, decode handle, initialization helpers for SPI/UART, and framing function prototypes.

## Important APIs/Data Structures
- Error/status constants include `QCAFRM_GATHER`, `QCAFRM_NOHEAD`, `QCAFRM_NOTAIL`, `QCAFRM_INVLEN`, and `QCAFRM_INVFRAME`.
- MTU/frame limits derive from Ethernet and VLAN header sizes.
- `enum qcafrm_state` encodes SPI hardware-length states, header states, length/reserved states, payload countdown, and footer states.
- `struct qcafrm_handle` stores current state, initial state, and payload offset.
- Inline initializers `qcafrm_fsm_init_spi()` and `qcafrm_fsm_init_uart()` select transport-specific initial states.

## Control Flow
The header contributes inline FSM initialization only. SPI begins at `QCAFRM_HW_LEN0`; UART begins at `QCAFRM_WAIT_AA1`. The remaining state transitions are implemented in `qca_7k_common.c`.

## Dependencies
It includes Ethernet/VLAN and Linux type headers for frame size constants and integer types.

## Integration Points
`qca_spi.c` and `qca_uart.c` use this header for MTU bounds, TX framing, RX decoding, and netdev buffer sizing. The common implementation exports the declared functions for transport modules.

## Risks
The enum uses large descending numeric values and payload length as a temporary state, which is compact but non-obvious. Changing min/max lengths affects both transport drivers. SPI and UART require different initial states; using the wrong initializer would make all RX frames fail decoding.

## Test/Build Signals
Compile-time coverage comes from both QCA transport drivers. Runtime validation is successful Ethernet frame exchange over SPI and UART with correct min/max MTU enforcement.
