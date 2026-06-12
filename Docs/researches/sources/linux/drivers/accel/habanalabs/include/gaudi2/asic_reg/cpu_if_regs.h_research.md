# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/cpu_if_regs.h

## Purpose
This large header maps the Gaudi2 `CPU_IF` MMIO block. It is the CPU-facing control and interrupt hub that exposes AXI override knobs, queue base/length programming, dirty-status and fault registers, and a broad interrupt fan-in covering TPC, MME, DMA, SRAM, HBM, HMMU, decoder, NIC, sync manager, ECO, SPI, and MSI-X sources.

## Important APIs/data structures
- AXI override and policy registers: `mmCPU_IF_ARUSER_OVR`, `AWUSER_OVR`, `ARUSER_MSB_OVR`, `AXCACHE_OVR`, `LOCK_OVR`, `PROT_OVR`, `MAX_OUTSTANDING`, `EARLY_BRESP_EN`, `FORCE_RSP_OK`.
- Basic fault/accounting registers: `CPU_SEI_INTR_*`, `AXI_SPLIT_*`, `TOTAL_*_CNT`, `INFLIGHT_*_CNT`.
- Address-window helpers: `SRAM_MSB_ADDR`, `CFG_MSB_ADDR`, `HBM_MSB_ADDR`, `PCIE_MSB_ADDR`.
- Queue management: `PF_PQ_PI`, `PQ_BASE_ADDR_*`, `PQ_LENGTH`, `CQ_BASE_ADDR_*`, `CQ_LENGTH`, `EQ_BASE_ADDR_*`, `EQ_LENGTH`, `EQ_RD_OFFS`, `QUEUE_INIT`.
- Interrupt families repeated as `*_INTR_STS`, `*_INTR_CLR`, `*_INTR_MASK`, including TPC, MME, HDMA, PDMA, SRAM, HBM, HMMU, DEC, NIC, and sync-manager error classes.
- NIC SPI interrupt arrays and ECO interrupt triplets.
- MSI-X generation and status arrays: `MSI_X_INTR_STS_*`, `CLR_*`, `MASK_*`, `MSI_X_BUSY_INTR_*`, `MSI_X_GEN_ADDR`, `MSI_X_GEN_DATA`, `MSI_X_GEN_AWPROT`.
- Address span: `0x4CC1104` through `0x4CC19D8`, 377 registers.

## Control flow
At runtime this block typically sits on multiple hot paths:
1. Early init programs AXI override policy and queue base/length registers.
2. Interrupt setup populates `*_MASK` registers and may clear stale causes.
3. Runtime handlers read `*_STS`, service the corresponding hardware block, then write `*_CLR`.
4. MSI-X support programs generation registers and monitors the busy/status arrays.

## Dependencies
- This header contains offsets only; field encodings must come from other generated headers or driver-local constants.
- Integrated with interrupt-handling, queue-management, and low-level CPU-facing transport code elsewhere in habanalabs.
- Closely coupled to the blocks named in the interrupt registers, including MME, DMA, HMMU, NIC, and DEC units.

## Integration points
- Top-level IRQ controller and MSI-X setup.
- CPU-to-device submission/completion queue initialization.
- Platform diagnostics that need a consolidated view of accelerator subsystem faults.

## Risks
- The file is broad and repetitive, so handler code can easily target the wrong `STS/CLR/MASK` triplet.
- Several interrupt families are split across numbered registers, which makes bit-to-source mapping error-prone.
- Queue base/length registers live in the same block as interrupt state; poor abstraction can mix control-plane and dataplane logic.

## Test/build signals
- Build signal: compile-time only.
- Runtime signal: IRQ delivery, queue bring-up, and MSI-X generation are the core validation surfaces.
- Stress or error-injection tests should verify that `STS`, `CLR`, and `MASK` behavior matches each interrupt family’s expectations.
