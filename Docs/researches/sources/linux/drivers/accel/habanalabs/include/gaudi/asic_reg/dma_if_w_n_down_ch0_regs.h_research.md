# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_w_n_down_ch0_regs.h

## Purpose
This generated header defines the register offsets for the west-north downstream channel 0 router-control block (`DMA_IF_W_N_DOWN_CH0`, prototype `RTR_CTRL`). It gives driver code symbolic access to per-channel downstream controls such as scrambling, rate limiting, non-linear address translation, end-to-end counters, and range-based security/privilege filters.

## Important APIs/data structures
- The API is the `mmDMA_IF_W_N_DOWN_CH0_*` macro namespace, covering offsets in the `0x4C1108`-`0x4C1CBC` range.
- Address-scrambling polynomial tables:
  `HBM_POLY_H3_[0..27]`, `SRAM_POLY_H3_[0..14]`, `SCRAM_SRAM_EN`, `SCRAM_HBM_EN`.
- Rate-limit controls:
  `RL_HBM_{EN,SAT,RST,TIMEOUT}`,
  `RL_PCI_{EN,SAT,RST,TIMEOUT}`,
  `RL_SRAM_{EN,SAT,RST,TIMEOUT,RED}`.
- End-to-end accounting and sizing:
  `E2E_{HBM,PCI}_{EN,WR_SIZE,RD_SIZE}`,
  `E2E_AW_*`, `E2E_AR_*` setup/count/wrap registers,
  plus per-HBM/per-subchannel counter families like `E2E_AW_HBM3_CH1_CTR_CNT`.
- Non-linear mapping controls:
  `NON_LIN_EN`, `NL_HBM_SEL_[0..1]`, `NL_SRAM_BANK_[0..4]`,
  `NL_SRAM_OFFSET_[0..9]`, `NL_HBM_OFFSET_[0..18]`, `NL_HBM_PC_SEL_[0..3]`.
- Range filter tables:
  `RANGE_SEC_*` and `RANGE_PRIV_*` families for both `AW` and `AR`, with `BASE_LOW/HIGH`, `MASK_LOW/HIGH`, and `HIT` registers.
- Miscellaneous routing/latency knobs:
  `PERM_SEL`, `RGL_CFG`, `RGL_TOKEN`, `RGL_SHIFT`, `RGL_WDT`, `RGL_EXPECTED_LAT`, `RGL_BANK_ID`.

## Control flow
The header itself has no executable branches, but the named tables imply a concrete programming sequence:
1. Select the permission mode with `PERM_SEL`.
2. Optionally load HBM/SRAM scrambling polynomials and enable scrambling.
3. Configure rate limiters for HBM, PCI, and SRAM traffic classes.
4. Set up E2E counter seeds, wrap thresholds, and payload sizes for read (`AR`) and write (`AW`) flows.
5. Enable non-linear mode and load SRAM/HBM bank and offset lookup tables if address remapping is required.
6. Populate security and privilege range windows for both read and write address paths.
7. Inspect `RANGE_*_HIT_*` and E2E count registers during debug or validation.

The register ordering follows these phases, which is useful evidence that the generation source was organized around functional sub-blocks.

## Dependencies
- Standalone macro header with no includes.
- Depends on MMIO helper routines and higher-level routing configuration code elsewhere in the driver.
- The `Prototype: RTR_CTRL` tag indicates it shares a template with other downstream channel headers, especially `dma_if_w_n_down_ch1_regs.h` and the south-channel variants.

## Integration points
- Used by code that configures the specific west-north downstream channel 0 path.
- Integrates with the top-level `dma_if_w_n_regs.h` block: top-level DMA interface policies govern the broader interface, while this header controls one downstream router instance beneath it.
- Has a near-identical sibling in `dma_if_w_n_down_ch1_regs.h`; software can likely share logic and swap only the macro prefix or base address selection.
- The security/privilege range tables likely interact with system-wide memory protection policy, since they distinguish secure vs. privileged address windows and separate read vs. write paths.

## Risks
- The file is dense and highly repetitive, so index or family mixups are easy: `AR` vs. `AW`, `SEC` vs. `PRIV`, `HBM` vs. `SRAM`, and `CH0` vs. `CH1` all differ only in name fragments.
- Non-linear remapping tables and scrambling polynomials are configuration-heavy features where partially programmed state could produce severe address translation or data-integrity failures.
- Counter set/wrap/count registers imply stateful hardware behavior; writing them in the wrong order could invalidate debug conclusions even if the address constants are correct.
- `HIT` registers are observational, not preventative; relying on them after the fact may reveal errors only once accesses have already been attempted.
- As an auto-generated register header, manual edits are not durable and should not be used to “fix” semantic misunderstandings.

## Test/build signals
- Build signal: compile-time risk is low because the header exports constants only.
- Structural signal: contiguous tables and mirrored `AW`/`AR` families indicate a complete router-control register image.
- Runtime signal: successful validation would likely show sane E2E counter increments, expected wrap behavior, and meaningful `RANGE_SEC_HIT_*` / `RANGE_PRIV_HIT_*` diagnostics when filters are exercised.
- Comparison signal: parity with the channel 1 and south-side variants is a useful sanity check when debugging address-base mistakes.
