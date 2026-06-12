# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_lan_pf_regs.h

## Purpose
`idpf_lan_pf_regs.h` defines PF-facing LAN register offsets and bit masks for queue tails, firmware mailbox queues, timesync command synchronization, interrupts, PCI function identity, and PF reset control/status.

## Important APIs/Data Structures
This header is macro-only. Key macro groups include PF Rx tail registers (`PF_QRX_TAIL`, `PF_QRX_BUFFQ_TAIL`), Tx common doorbells (`PF_QTX_COMM_DBELL`), firmware admin receive/transmit queue registers (`PF_FW_ARQ*`, `PF_FW_ATQ*`), timesync command masks (`PF_GLTSYN_CMD_SYNC_*`), interrupt dynamic control and ITR registers (`PF_GLINT_DYN_CTL`, `PF_GLINT_ITR`), OICR registers, function RID fields, and reset trigger/status/control registers (`PFGEN_RTRIG`, `PFGEN_RSTAT`, `PFGEN_CTRL`).

## Control Flow
There is no executable control flow. The macros encode address arithmetic and field masks used by device-specific register initialization and runtime MMIO access. Callers select a queue or interrupt vector index and expand the macro to the BAR-relative offset.

## Dependencies
The masks use Linux bit helpers such as `BIT()` and `GENMASK()`, expected to be available through includers. The offsets are consumed by PF register operation code outside this file and by PTP code through initialized `idpf_ptp_dev_clk_regs` pointers.

## Integration Points
PF device operations use these definitions to populate register pointers in the adapter's register-op callbacks. Mailbox setup uses PF firmware admin queue offsets. Interrupt allocation/enable paths use the dynamic control and ITR masks. PTP setup uses the timesync command masks and PF timesync register mappings. Reset detection and triggering use `PFGEN_RSTAT` and `PFGEN_CTRL/PFGEN_RTRIG` semantics.

## Risks
These macros are hardware ABI. Incorrect base offsets, stride assumptions, or masks can corrupt unrelated registers or leave queues/interrupts nonfunctional. PF ITR spacing differs from VF spacing, so sharing formulas across PF/VF code without choosing the right header is unsafe. Reset status masks must match firmware behavior, or reset completion polling can hang or complete prematurely.

## Test/Build Signals
Build signals are clean preprocessing and no missing bit-helper definitions in includers. Runtime signals include successful PF mailbox initialization, interrupt enablement, queue tail writes, PTP command execution, and reset completion detection. Register-level failures usually surface as mailbox timeouts, queues that never progress, missing interrupts, or reset timeout warnings.
