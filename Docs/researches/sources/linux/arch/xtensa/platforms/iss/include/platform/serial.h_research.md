# Research: sources/linux/arch/xtensa/platforms/iss/include/platform/serial.h

**Purpose**
Provides the minimal serial-platform constant needed so generic 8250 early code can compile for ISS even though the simulator has no real UART baud clock.

**Important APIs/Data Structures**
- Macro `BASE_BAUD 0`.

**Control Flow**
There is no control flow; the header simply supplies a placeholder baud value.

**Dependencies**
- Included by early serial code expecting a platform `BASE_BAUD`.

**Integration Points**
- Lets generic serial/earlycon code compile against ISS platform headers without inventing hardware registers.

**Risks**
- A zero baud rate is only safe because ISS console I/O bypasses real UART programming; accidental reuse in real 8250 paths would be misleading.

**Test/Build Signals**
- Build signal: header-only contract for compilation.
- No runtime signal.
