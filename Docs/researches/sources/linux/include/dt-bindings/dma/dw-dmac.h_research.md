# Research: sources/linux/include/dt-bindings/dma/dw-dmac.h

## Purpose
Defines protection-control bit values for Synopsys DesignWare DMAC device-tree bindings. These bits describe privilege, bufferability, and cacheability attributes for AHB transactions.

## Important APIs/Data Structures
Exports `DW_DMAC_HPROT1_PRIVILEGED_MODE`, `DW_DMAC_HPROT2_BUFFERABLE`, and `DW_DMAC_HPROT3_CACHEABLE`, each as a single bit suitable for OR-ing into a protection field.

## Control Flow
No executable flow. DTS encodes protection flags using these macros, and the DW DMAC driver writes the resulting bitfield into hardware configuration.

## Dependencies
No includes. It depends on the DesignWare DMAC binding and hardware mapping these DT bits one-to-one to AHB `HPROT[3:1]` signals.

## Integration Points
Used by platform DTS files where DMA transactions require specific bus protection attributes. The constants integrate DT descriptions with the DMAC channel configuration path.

## Risks
Misconfigured protection bits can cause illegal transactions or cache-coherency/performance issues. The header exposes raw bits and does not enforce platform policy.

## Test/Build Signals
Build signals are DTS preprocessing success. Runtime signals are successful DMA transfers without bus faults, security violations, or coherency problems linked to HPROT settings.
