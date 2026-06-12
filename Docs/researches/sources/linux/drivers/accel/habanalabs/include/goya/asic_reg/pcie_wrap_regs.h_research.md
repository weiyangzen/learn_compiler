# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/pcie_wrap_regs.h

## Purpose
This header defines the MMIO layout of the PCIe wrapper block around the Goya PCIe core. The wrapper appears to bridge AXI-facing requesters, PCIe transactions, queue/doorbell machinery, ASID tagging, protocol overrides, and error/drain controls.

## Important APIs/Data Structures
The `mmPCIE_WRAP_*` namespace exposes several distinct families: PHY reset and outstanding-transaction control, a detailed indirect AXI master interface (`IND_AW*`, `IND_W*`, `IND_AR*`, `IND_R*`, `IND_B*`), parallel slave-side metadata registers (`SLV_AWMISC_*`, `SLV_ARMISC_*`), queue and doorbell state such as `MAX_QID`, `DB_BASE_ADDR_*`, `DB_MASK`, `SQ_BASE_ADDR_*`, `SQ_POP_*`, and `DB_INTR_*`, translation attributes like `MMU_BYPASS_*` and `ASID_DMA_*`, protocol override registers (`CACHE_OVR`, `LOCK_OVR`, `PROT_OVR`, `ARUSER_OVR`, `AWUSER_OVR` and LBW variants), and tail-end interrupt/error/drain controls.

## Control Flow
The register naming suggests multiple operating flows. Initialization likely resets the PHY, sets queue/doorbell base addresses, programs MMU-bypass and ASID policy, and establishes protocol overrides. Operational code can use the indirect AXI interface to synthesize transactions through the wrapper, while runtime maintenance may drain traffic, inspect outstanding transaction state, or service wrapper-generated interrupts and AXI errors.

## Dependencies
This block depends on the PCIe core on one side and internal AXI masters/slaves on the other. It also depends on external field semantics not present in this header, plus higher-level queue management code that knows how many doorbells, queues, and DMA streams the wrapper exposes.

## Integration Points
The queue and doorbell registers integrate with submission/completion transport between host and device. The ASID and `ARUSER`/`AWUSER` override registers integrate with the Goya MMU and address-translation model. The indirect AXI channel registers integrate with debug, firmware-assisted access, or low-level bootstrap routines that need to issue transactions without a full software stack.

## Risks
The wrapper crosses protocol domains, so configuration errors can be subtle. Wrong queue base addresses or masks can break host/device signaling, incorrect ASID or bypass settings can violate isolation, and override registers can silently force attributes that mask deeper issues. The indirect interface also looks handshaked; software that ignores valid/response ordering could observe incomplete or stale transactions.

## Test/Build Signals
Build-time confidence is limited to macro resolution. Runtime validation would include successful host doorbell delivery, functioning queue pops, correct DMA address translation under programmed ASIDs, stable behavior when indirect AXI transactions are issued, and meaningful error or drain-state reporting from the interrupt and AXI error registers.
