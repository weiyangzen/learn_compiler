# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma_if_e_n_down_ch1_regs.h

## Purpose
This header is the channel-1 counterpart to the north downstream router-control register map. It defines symbolic MMIO addresses for `DMA_IF_E_N_DOWN_CH1` and exposes the policy/configuration surface for routing, protection, scrambling, bandwidth control, non-linear mapping, and end-to-end countering on downstream channel 1.

## Important APIs/Data Structures
The file consists of 437 `#define` constants named `mmDMA_IF_E_N_DOWN_CH1_*`. The register families mirror the channel-0 file almost exactly, which is itself an important structural fact: software can treat channel 1 as the same logical hardware surface at a different base address.

Key macro families are:

- `PERM_SEL` for top-level permission behavior.
- `HBM_POLY_H3_*` and `SRAM_POLY_H3_*` for polynomial-table programming.
- `SCRAM_SRAM_EN` and `SCRAM_HBM_EN` for path scrambling.
- `RL_HBM_*`, `RL_PCI_*`, `RL_SRAM_*` for per-target rate-limiter control and telemetry.
- `E2E_HBM_*`, `E2E_PCI_*`, `E2E_AR_*`, `E2E_AW_*`, plus detailed `E2E_*_HBM{0..3}_CH{0,1}_CTR_{WRAP,CNT}` registers for monitored traffic accounting.
- `NON_LIN_EN`, `NL_SRAM_BANK_*`, `NL_SRAM_OFFSET_*`, `NL_HBM_SEL_*`, `NL_HBM_OFFSET_*`, `NL_HBM_PC_SEL_*` for non-linear address transformation.
- `RANGE_SEC_*`, `RANGE_PRIV_*`, and `RANGE_*_HIT_*` for secure and privileged window definition and hit reporting.
- `RGL_*` registers for guard/router-local configuration, expected tokens, bank IDs, and watchdog control.

## Control Flow
The header has no executable statements. The practical control flow implied by the register map is:

1. Bring channel 1 into the desired permission mode.
2. Load HBM/SRAM scrambling or polynomial parameters if those features are enabled.
3. Configure and reset rate limiters for the external memory domains touched by this path.
4. Enable end-to-end monitoring and define counter sizes/wrap conditions.
5. Program non-linear remapping tables where address swizzling is required.
6. Install secure/privileged region filters for reads and writes.
7. Inspect range-hit, routing-guard, and E2E count registers during operation or debug.

What matters is that configuration happens in coordinated phases; the file itself simply names the addresses involved.

## Dependencies
At the source level this header has no dependencies except the C preprocessor. In real use it depends on:

- MMIO access helpers provided elsewhere;
- hardware bitfield definitions and programming rules not included here;
- call sites that deliberately choose the `CH1` namespace instead of `CH0`.

Because the file is generated and address-only, correctness depends heavily on external sequencing code.

## Integration Points
This header integrates into channel-specific setup code for the north downstream DMA interface. Important integration surfaces inferred from the names are:

- traffic shaping and timeout handling through `RL_*`;
- security/privilege enforcement through `RANGE_SEC_*` and `RANGE_PRIV_*`;
- remapping setup through the `NON_LIN_*` and `NL_*` tables;
- observability via E2E counter blocks and hit registers;
- watchdog/guard programming through `RGL_*`.

Its strongest integration relationship is symmetry with `dma_if_e_n_down_ch0_regs.h`: higher-level code can likely share the same register-programming template and vary only the namespace/base.

## Risks
- Copy/paste integration mistakes are especially likely because channel 0 and channel 1 names differ only in the `CH0`/`CH1` segment.
- The presence of secure and privileged range filters means an address typo can become a security bug, not just a functional one.
- Detailed counter blocks for multiple HBM instances and subchannels create high indexing complexity.
- Any software assumption that all sibling files are identical except base address should still be verified when regenerating hardware headers.
- As with all generated register maps, local edits are a maintenance hazard.

## Test/Build Signals
The immediate build signal is successful preprocessing/compilation when included. There is no executable code here, so validation must come from integration:

- channel-1 initialization code compiling cleanly against this namespace;
- readback of programmed configuration from `RL_*`, `RANGE_*`, and `NON_LIN_*` registers;
- traffic tests that exercise E2E counters and hit registers on channel 1 specifically;
- comparison tests that confirm expected symmetry with channel 0 without accidentally aliasing the wrong base.

The file’s own quality signals are consistent naming, mirrored structure, and orderly address progression through the channel-1 register space.
