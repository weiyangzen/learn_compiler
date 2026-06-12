# Research: sources/linux/drivers/infiniband/hw/hfi1/chip_registers.h

## Purpose

This header defines the HFI1 hardware CSR map. It is a register-address and bitfield catalog for CCE, ASIC, MISC, DC/DCC/LCB/DC8051, RXE, TXE, SDMA, PIO, and PCIe configuration areas.

## Important APIs/Data Structures

- Base address macros define major register blocks such as `CCE`, `ASIC`, `MISC`, `DC_TOP_CSRS`, `RXE`, `TXE`, `DCC_CSRS`, `DC_LCB_CSRS`, `DC_8051_CSRS`, and `PCIE`.
- Register macros name individual CSRs, for example `DCC_CFG_PORT_CONFIG`, `ASIC_EEP_ADDR_CMD`, `CCE_ERR_STATUS`, `RCV_CTXT_CTRL`, `RCV_HDR_HEAD`, `SEND_CTXT_CTRL`, `SEND_DMA_CTRL`, and `SEND_EGRESS_ERR_STATUS`.
- Field macros provide `_SHIFT`, `_MASK`, and `_SMASK` values for register packing and unpacking.
- Count and index constants describe hardware arrays: interrupt CSRs, MSIX tables, RX/TX counters, RSM instances, TID flows, SDMA engines, and PIO/send memory blocks.

## Control Flow

There is no executable control flow. Runtime code uses these definitions through `read_csr()`, `write_csr()`, and field-composition helpers in other files. The implicit flow is: choose a hardware block macro, add an offset, then mask or shift the returned value according to the matching field macros.

## Dependencies

- Uses kernel bit helpers such as `BIT_ULL()` through including contexts.
- Is included by `chip.h`, which layers driver-facing helper functions and declarations over this raw register map.

## Integration Points

- Initialization, interrupt handling, send/receive setup, link management, firmware loading, EPROM, QSFP/I2C, debugfs, and counter readers all depend on these definitions to address hardware.
- Error handling code maps error status bits here to counter enums and diagnostics in `chip.h` and implementation files.
- User and kernel receive/send context code relies on the distinction between per-context CSR blocks and mappable user context regions.

## Risks

- This file is effectively hardware ABI. Any address, reset value, shift, or mask error can program the wrong device state or misinterpret fault status.
- Many fields are large constants with similar names; accidental substitution between clear, mask, status, and enable CSRs is easy to miss in review.
- Because the file has no type checking beyond macro expansion, integration tests must catch semantic register mistakes.

## Test/Build Signals

- Build signal is broad: any undefined or malformed macro breaks HFI1 compilation.
- Runtime signals include correct device probe, firmware handshakes, receive/send context allocation, interrupt delivery, link state transitions, and meaningful debugfs counter/error output.
- Hardware error counters such as CSR read/write bad address or parity errors are important indicators of wrong register usage.
