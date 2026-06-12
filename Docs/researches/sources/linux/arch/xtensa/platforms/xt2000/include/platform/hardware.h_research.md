# Research: sources/linux/arch/xtensa/platforms/xt2000/include/platform/hardware.h

**Purpose**
Defines XT2000 board-specific interrupt numbers and MMIO addresses for the SONIC NIC, cascaded PCI IRQs, and LED display.

**Important APIs/Data Structures**
- Macros `SONIC83934_INTNUM`, `SONIC83934_ADDR`, `IRQ_PCI_A/B/C`, and `XT2000_LED_ADDR`.

**Control Flow**
Header-only constant definitions; no control flow.

**Dependencies**
- Xtensa core interrupt/IO-address macros.

**Integration Points**
- Consumed by XT2000 setup code and any drivers or bridge code that need fixed board resource addresses.

**Risks**
- Incorrect constants misroute interrupts or point drivers at the wrong MMIO ranges with no compile-time protection.

**Test/Build Signals**
- Build signal: board resource constants participate in platform device registration.
- No direct runtime signal beyond board-device behavior.
