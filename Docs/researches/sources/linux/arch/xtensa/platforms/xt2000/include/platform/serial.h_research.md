# Research: sources/linux/arch/xtensa/platforms/xt2000/include/platform/serial.h

**Purpose**
Defines XT2000 DUART interrupt lines, addresses, and base baud derived from the external crystal.

**Important APIs/Data Structures**
- Macros `DUART16552_1_INTNUM`, `DUART16552_2_INTNUM`, `DUART16552_1_ADDR`, `DUART16552_2_ADDR`, `DUART16552_XTAL_FREQ`, and `BASE_BAUD`.

**Control Flow**
Header-only constant definitions for serial hardware.

**Dependencies**
- Xtensa core/IO macros.

**Integration Points**
- Used by XT2000 serial platform-device setup and any 8250-related code targeting this board.

**Risks**
- Wrong address/endian assumptions break console/serial very early, making debugging harder.
- Clock constants directly affect UART divisor programming.

**Test/Build Signals**
- Build signal: constants feed the board setup file.
- No direct runtime diagnostics from the header itself.
