# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/mme1_rtr_regs.h

## Purpose
This header defines the register offsets for the first MME router block (`MME1_RTR`). It exposes the programmable routing, arbitration, credit, split, range-window, regulator, and scrambling controls around one MME fabric endpoint.

## Important APIs/data structures
The `mmMME1_RTR_*` register families include HBW read-request arbitration, HBW max-credit and per-class credit registers, HBW read-response and write request/response arbitration groups, the parallel LBW arbitration and credit groups, debug arbitration registers, ten split coefficients plus split read/write controls, HBW and LBW range-hit/mask/base arrays, `RGLTR` and result registers, and tail `SCRAMB_EN` / `NON_LIN_SCRAMB` controls.

## Control flow
The register map suggests a staged router bring-up flow. Software first configures directional arbitration and credits for HBW and LBW paths, then tunes split policy and throttling, then loads address windows, and finally uses regulator or scramble controls if those features are required. Observability comes from hit/result registers and debug arbitration state rather than a single consolidated status word.

## Dependencies
Field encoding is provided by `mme1_rtr_masks.h`. `goya_blocks.h` assigns `mmMME1_RTR_BASE`, `MME1_RTR_MAX_OFFSET`, and a matching funnel section, which gives additional context for debug/trace integration. `goya_regs.h` makes the block available in the whole-device namespace.

## Integration points
This router is tightly coupled to MME traffic, but in this subset it also serves as a useful comparison point with `dma_nrtr_regs.h`: both expose split/range/regulator/scramble controls, indicating a repeated interconnect-block design pattern across accelerator domains.

## Risks
The register space mixes functional traffic control with debug and validation features, so partial reconfiguration can have broad side effects. The many similarly named directional arbiters make table-driven code attractive, but any indexing bug would silently rewire priorities. The `WPLIT` spelling must be treated as a fixed hardware name, not normalized.

## Test/build signals
Build signals are successful inclusion and alignment with the mask header. Runtime signals include range-hit reporting, regulator read/write results, and the readback-visible arbitration and split registers. Because this block governs routed traffic, correctness is often best inferred from downstream MME behavior and congestion characteristics.
