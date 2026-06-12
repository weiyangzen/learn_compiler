# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_masks.h

## Purpose
This header defines field-level metadata for the MME1 router block. It is the most detailed router mask file in this subset, covering arbitration and credits for both HBW and LBW read/write request and response paths around the first MME router instance.

## Important APIs/data structures
The file exports `MME1_RTR_*_SHIFT` and `MME1_RTR_*_MASK` macros. Important structures are directional arbitration fields for HBW and LBW request/response paths, per-direction max-credit registers, distinct credit controls for HBW RD-RS, HBW WR-RQ, HBW RD-RQ, and LBW SRAM master/slave paths, debug arbitration and max-credit fields, split-policy fields, HBW and LBW range-hit/mask/base fields, regulator fields, and scramble/non-linear scramble enable bits.

## Control flow
These masks support a router-configuration sequence similar to `dma_nrtr_masks.h` but with more explicit per-traffic-class separation. Software can compose directional priority encodings, load class-specific credits, define split and rate-limit behavior, establish range windows, and enable validation or scrambling mechanisms before the MME traffic starts flowing.

## Dependencies
The masks pair directly with `mme1_rtr_regs.h`. `goya_regs.h` includes the file, and `goya_masks.h` relies on the same aggregated register universe even though it does not define MME-router-specific convenience composites.

## Integration points
This file integrates with the MME datapath and the wider fabric-routing model exposed elsewhere in the Goya register set. Conceptually it is the MME-local analogue of `dma_nrtr_masks.h`, but with field names tailored to the traffic classes and credits relevant to the MME router.

## Risks
The breadth and repetition of the field names make lane confusion likely. The distinction between HBW and LBW, request and response, and the different local/neighbor directions is easy to lose during manual register composition. Scrambler and regulator fields at the end also show that the block mixes functional routing policy with validation features, which raises accidental cross-feature interference risk.

## Test/build signals
Build signals are successful reference resolution through `goya_regs.h`. Runtime signals are more indirect and depend on readback of router configuration, range-hit indicators, regulator result fields, and behavior under routed MME traffic. Because the file is pure metadata, most failures emerge only under integration load.
