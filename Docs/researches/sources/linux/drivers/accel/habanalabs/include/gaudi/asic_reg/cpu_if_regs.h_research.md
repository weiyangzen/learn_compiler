# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/cpu_if_regs.h

## Purpose
This auto-generated header assigns MMIO addresses for Gaudi's `CPU_IF` register block. It gives software the canonical offsets for CPU AXI-attribute overrides, queue initialization, producer/completion/event queue setup, transaction counters, and several interrupt status/clear/mask groups.

## Important APIs/data structures
- AXI override/configuration registers:
  - `mmCPU_IF_ARUSER_OVR`, `mmCPU_IF_AWUSER_OVR`, `mmCPU_IF_AXCACHE_OVR`, `mmCPU_IF_LOCK_OVR`, `mmCPU_IF_PROT_OVR`
  - Matching enable/control registers such as `mmCPU_IF_ARUSER_OVR_EN` and `mmCPU_IF_AWUSER_OVR_EN`
  - Policy registers like `mmCPU_IF_MAX_OUTSTANDING`, `mmCPU_IF_EARLY_BRESP_EN`, `mmCPU_IF_FORCE_RSP_OK`, `mmCPU_IF_CPU_MSB_ADDR`
- Queue registers:
  - `mmCPU_IF_PF_PQ_PI`
  - primary queue base/high/length registers
  - completion queue base/high/length registers
  - event queue base/high/length/read-offset registers
  - `mmCPU_IF_QUEUE_INIT`
- Observability registers:
  - `mmCPU_IF_TOTAL_WR_CNT`, `mmCPU_IF_INFLIGHT_WR_CNT`
  - `mmCPU_IF_TOTAL_RD_CNT`, `mmCPU_IF_INFLIGHT_RD_CNT`
- Interrupt groups:
  - TPC, DMA, SRAM, NIC, DMA_IF, and HBM single/double-error status/clear/mask triplets
  - PLL/NIC/DMA/DMA_IF SEI status/clear/mask triplets

## Control flow
- The header itself contains no executable logic; runtime code uses these constants as MMIO destinations.
- Typical control flow implied by the register set is:
  - program AXI override behavior and outstanding-request limits;
  - initialize PQ/CQ/EQ ring bases and sizes;
  - trigger queue setup through `mmCPU_IF_QUEUE_INIT`;
  - poll or read inflight/total counters for diagnostics;
  - service interrupt blocks by reading `*_STS`, writing `*_CLR`, and adjusting `*_MASK`.

## Dependencies
- This file is self-contained aside from normal preprocessor usage.
- It is auto-generated and paired conceptually with other Gaudi register headers rather than handwritten driver logic.

## Integration points
- Included by Gaudi driver code that needs to bring up CPU-visible queues or service CPU_IF-related interrupts.
- Works alongside queue descriptor definitions such as `qman_if.h`; this header gives the MMIO addresses while common queue headers define the data written into those queues.
- The wide interrupt namespace connects the CPU interface block to TPC, DMA, NIC, SRAM, HBM, and DMA interface error reporting paths.

## Risks
- Because the file is generated, local edits would be fragile and likely overwritten; consumers should treat it as authoritative source data.
- There are no field masks here, only addresses. Callers must combine this header with the correct bitfield definitions or literal values when writing registers.
- CPU_IF contains queue setup and interrupt handling knobs in one namespace, so using the wrong symbol can produce subtle bring-up or error-handling bugs.

## Test/build signals
- Build-time failures will occur if driver code references missing or renamed `mmCPU_IF_*` symbols after register-generation changes.
- Runtime signals include successful queue initialization, expected transaction-counter movement, and correct interrupt clear/mask behavior.
- The dense status/clear/mask triplets make it straightforward to spot integration mistakes during review: a correct handler should usually reference all three members of a given interrupt family.
