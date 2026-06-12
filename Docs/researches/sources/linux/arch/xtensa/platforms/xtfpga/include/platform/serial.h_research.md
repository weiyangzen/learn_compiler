# Research: sources/linux/arch/xtensa/platforms/xtfpga/include/platform/serial.h

**Purpose**
Defines XtFPGA `BASE_BAUD` as a live read from the FPGA clock-frequency register.

**Important APIs/Data Structures**
- Macro `BASE_BAUD (*(long *)XTFPGA_CLKFRQ_VADDR / 16)`.

**Control Flow**
Header-only expression; no control flow.

**Dependencies**
- XtFPGA hardware-register definitions.

**Integration Points**
- Used by serial/early console code so UART configuration tracks the actual FPGA bitstream clock rather than a fixed constant.

**Risks**
- Because the macro dereferences MMIO directly, it assumes the FPGA register mapping is already valid whenever `BASE_BAUD` is used.

**Test/Build Signals**
- Build signal: compile-time platform serial contract.
- Runtime signal: serial divisor correctness depends on this read.
