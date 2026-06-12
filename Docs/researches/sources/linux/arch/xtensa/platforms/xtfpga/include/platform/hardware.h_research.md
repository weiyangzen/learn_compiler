# Research: sources/linux/arch/xtensa/platforms/xtfpga/include/platform/hardware.h

**Purpose**
Defines XtFPGA/xtavnet interrupt assignments, IO addresses, FPGA control registers, and on-board Ethernet/USB resource ranges.

**Important APIs/Data Structures**
- Interrupt macros `DUART16552_INTNUM`, `OETH_IRQ`, `C67X00_IRQ`.
- Address/size macros for UART, FPGA registers, DIP switches, software reset, Ethernet MAC/SRAM, and USB controller.

**Control Flow**
Header-only board constant definitions.

**Dependencies**
- Xtensa core interrupt and KIO-address conventions.

**Integration Points**
- Consumed by XtFPGA board setup, serial header, and platform device registration for Ethernet/USB/UART.

**Risks**
- These constants are the hardware contract; mistakes break clocks, resets, IRQ routing, or device resource windows system-wide.

**Test/Build Signals**
- Build signal: constants feed board setup and optional driver registration.
- No direct runtime diagnostics in the header.
