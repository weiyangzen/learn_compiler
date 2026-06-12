# Research: sources/linux/drivers/bluetooth/btintel_pcie.h

## Purpose
`btintel_pcie.h` defines the Intel Bluetooth PCIe transport ABI for the driver implementation. It provides CSR offsets, bitfields, queue sizes, packet-type constants, ring/descriptor/context structures, and inline register helpers used by `btintel_pcie.c`.

## Important APIs/data structures
- Register map constants:
  - CSR base and offsets such as `BTINTEL_PCIE_CSR_FUNC_CTRL_REG`, `BTINTEL_PCIE_CSR_BOOT_STAGE_REG`, `BTINTEL_PCIE_CSR_IPC_SLEEP_CTL_REG`, MSI-X cause/mask/IVAR registers, and DBGC memory addresses.
- Bit definitions:
  - function-control bits,
  - boot-stage bits,
  - MSI-X interrupt cause bits,
  - state bits for D0/D3 and internal driver flags.
- Queue and transport sizing:
  - `BTINTEL_PCIE_TX_DESCS_COUNT`, `BTINTEL_PCIE_RX_DESCS_COUNT`
  - `BTINTEL_PCIE_BUFFER_SIZE`
  - `BTINTEL_PCIE_TX_WAIT_TIMEOUT_MS`
  - DBGC fragment/buffer sizes.
- DMA/ring structures:
  - `struct ctx_info`
  - `struct tfd`, `struct urbd0`, `struct frbd`, `struct urbd1`, `struct rfh_hdr`
  - `struct data_buf`, `struct ia`, `struct txq`, `struct rxq`
  - `struct btintel_pcie_dbgc`
  - `struct btintel_pcie_dump_header`
  - `struct btintel_pcie_data`
- Inline MMIO helpers:
  - `btintel_pcie_rd_reg32()`, `btintel_pcie_rd_reg8()`
  - `btintel_pcie_wr_reg32()`, `btintel_pcie_wr_reg8()`
  - `btintel_pcie_set_reg_bits()`, `btintel_pcie_clr_reg_bits()`
  - `btintel_pcie_rd_dev_mem()`

## Control flow
- This header is declarative, but it determines the concrete data layout for the PCIe transport state machine.
- `struct btintel_pcie_data` is the central runtime object that ties together:
  - PCI resources,
  - interrupt bookkeeping,
  - cached boot/image state,
  - waitqueues for alive/TX completion,
  - RX workqueue,
  - DMA pool allocations,
  - TX/RX queues and DBGC dump state.
- The inline register accessors are the low-level substrate for nearly every operation in `btintel_pcie.c`, from probe through suspend/resume and recovery.

## Dependencies
- Kernel PCI, DMA, workqueue, sk_buff, waitqueue, and MMIO infrastructure.
- Bluetooth core types for `struct hci_dev`.
- Shared Intel TLV structures from [`btintel.h`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btintel.h:1), referenced indirectly by the implementation.

## Integration points
- Included directly by [`btintel_pcie.c`](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/bluetooth/btintel_pcie.c:1).
- The structure layouts here must match firmware expectations for:
  - context information,
  - transfer/completion descriptors,
  - RX framing,
  - debug buffer fragments.
- The enum and flag values are also consumed implicitly by the shared Intel boot/event code when `btintel_pcie.c` coordinates with `btintel.c`.

## Risks
- Packed descriptor and context layouts are hardware ABI. Any accidental field change, alignment drift, or bitfield reinterpretation can break DMA communication catastrophically.
- The file contains many magic offsets and sizes; unsupported hardware generations will require careful extension rather than ad hoc changes.
- Bitfield-based structures such as `ctx_info`, `urbd0`, `urbd1`, and `rfh_hdr` are compiler-layout-sensitive, so cross-architecture assumptions should be treated cautiously.
- `struct btintel_pcie_data` is large and mutation-heavy; incorrect initialization or partial teardown can leave stale waitqueue/IRQ/DMA state visible to the implementation.

## Test/build signals
- Build signal: successful compilation of `btintel_pcie.c` is a strong check that type names and helpers remain consistent.
- Runtime validation signals:
  - controller accepts context information and queue doorbells,
  - boot-stage and interrupt bits decode correctly,
  - RX framing lengths and packet types are interpreted correctly,
  - DBGC/coredump fragments produce parseable outputs.
- Low-level regression indicators are usually runtime-only: DMA timeouts, invalid packet-type logs, boot-stage mismatches, or failed D0/D3 transitions point back to constants or structure layout problems in this header.
