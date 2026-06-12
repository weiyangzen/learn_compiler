# Research: sources/linux/drivers/net/wireless/quantenna/qtnfmac/pcie/topaz_pcie_regs.h

## Purpose
This header defines Topaz PCIe DMA interrupt, IPC interrupt, and legacy INTx register offsets and bit encodings used by the Topaz transport.

## Important APIs/Data Structures
The header is macro-only. It defines DMA write/read interrupt status, mask, clear, error, and IMWR address registers; LHOST IPC4 interrupt/mask registers; Topaz root-complex IRQ numbers for TX done, endpoint reset, TX stop, RX done, power management, and control; M2L control interrupt registers; `TOPAZ_IPC_IRQ_WORD`; and legacy INTx config offset/assert bit.

## Control Flow
There is no control flow. `topaz_pcie.c` uses these macros to program RX interrupt delivery, disable RX interrupts by redirecting IMWR to a dummy DMA address, signal endpoint events, reset the endpoint, handle power-management interrupts, and deassert/check legacy INTx.

## Dependencies
The header expects `BIT()` from Linux headers in including files. It is hardware-layout data for Topaz and is tightly coupled to Topaz PCIe BAR mapping in `pcie.c` and `topaz_pcie.c`.

## Integration Points
Topaz transport code uses DMA IMWR register macros in `setup_rx_irqs`, `enable_rx_irqs`, and `disable_rx_irqs`; IPC macros to signal TX done, reset, TX stop, RX done, PM, and control events; and INTx macros in the interrupt handler. The protocol states in `topaz_pcie_ipc.h` provide the BDA-side state machine that these interrupts drive.

## Risks
Wrong offsets or IRQ numbers can leave interrupts disabled, generate the wrong endpoint event, or fail to deassert legacy interrupts. Because shared INTx can be used, incorrect `TOPAZ_ASSERT_INTX` handling may cause spurious IRQ claims or missed interrupts.

## Test/Build Signals
Build validation is limited to macro availability. Runtime validation should check MSI and legacy INTx modes, RX interrupt masking/unmasking, endpoint reset, TX stop/wake signaling, RX-done notification cadence, PM IRQ delivery, and absence of DMA interrupt errors.
