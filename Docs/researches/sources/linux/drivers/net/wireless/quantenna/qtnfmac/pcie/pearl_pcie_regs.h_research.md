# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie_regs.h

## Purpose
This header maps Pearl PCIe HDP, HHBM, interrupt, legacy INTx, and SYSCTL register offsets and bit definitions for the Pearl PCIe transport.

## Important APIs/Data Structures
The header is macro-only. It defines register address macros such as `PCIE_HDP_INT_STATUS`, `PCIE_HDP_INT_EN`, descriptor pointer/count registers, HHBM queue and pool registers, PCIe interrupt/mask registers, and SYSCTL interrupt offsets. It also defines HHBM control bits, HDP interrupt status bits, MSI/INTx bits, and IPC IRQ word construction for Pearl LHOST interrupts.

## Control Flow
There is no control flow. `pearl_pcie.c` uses these macros to calculate MMIO addresses from mapped BAR bases, configure DMA queues, enable/disable interrupts, clear interrupt status, deassert INTx, initialize HHBM, and signal endpoint IPC/reset interrupts.

## Dependencies
The header expects Linux `BIT()` to be available through including source files. It is tightly coupled to Pearl hardware register layout and `pearl_pcie.c`.

## Integration Points
Pearl transport code writes HDP host descriptor registers for TX, reads DMA count registers for TX reclaim and debugfs stats, writes HHBM buffer pointers for RX buffer publishing, uses `PCIE_HDP_INT_*` bits in the ISR, and writes SYSCTL IRQ words for IPC and reset. `pearl_pcie_ipc.h` supplies protocol-level state bits layered on top of these register accesses.

## Risks
Register offsets and bit definitions are hardware ABI. A wrong offset can corrupt unrelated device state or make interrupts/DMA fail silently. Legacy INTx deassertion depends on the correct config offset and assert bit. Some register aliases share offsets, so code must use the intended semantic macro for readability and avoid accidental double use.

## Test/Build Signals
Build signals are mostly include and macro availability. Runtime validation should focus on IRQ enable/status behavior, TX/RX DMA count movement, HHBM initialization, INTx deassertion when MSI is disabled, and debugfs HDP/IRQ counters matching actual traffic.
