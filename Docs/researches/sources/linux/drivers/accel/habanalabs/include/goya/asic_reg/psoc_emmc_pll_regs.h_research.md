# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/psoc_emmc_pll_regs.h

## Purpose
This header defines the pSOC PLL register block dedicated to the eMMC clock domain. It exposes the programmable divider and lock-monitoring controls needed to synthesize, distribute, and validate the clock feeding eMMC-related logic.

## Important APIs/Data Structures
The interface is the `mmPSOC_EMMC_PLL_*` macro family. Key registers are the core PLL tuning words `NR`, `NF`, `OD`, `NB`, `CFG`, loss-of-lock and lock interrupt controls, data-change and reset registers, divider factor/command/select/enable arrays for four outputs, divider busy indicators, a clock gater and relaxed clock controls, plus reference-counter and frequency-stability registers such as `REF_CNTR_PERIOD`, thresholds, `PLL_NOT_STABLE`, and `FREQ_CALC_EN`.

## Control Flow
The implied sequence is standard PLL bring-up: program numerator/feedback/output-divider values, assert any required configuration update or reset sequencing, configure downstream dividers, wait for busy indications to clear and lock monitoring to settle, then gate or expose the resulting clocks. Stability counters and threshold registers support a later validation or watchdog path.

## Dependencies
This block depends on the common PLL hardware prototype used elsewhere in the SoC, and on eMMC consumers that require a correctly derived frequency. Bit-level semantics are not present here, so callers also depend on companion documentation or existing driver logic for safe tuning values.

## Integration Points
The obvious integration point is the eMMC controller clock tree. Divider outputs and gate controls likely feed either the controller core, bus interface, or sampling logic, while lock-loss and reference-threshold registers integrate with clock-health monitoring during boot or resume.

## Risks
PLL programming has strong sequencing risk: changing factors while the clock is in use can stall or destabilize the consumer domain. Divider arrays and busy flags also suggest partial-update hazards if only some outputs are reprogrammed. Mis-set thresholds could either hide instability or generate false alarms.

## Test/Build Signals
Compilation simply validates the macro namespace. Runtime signals would be lock acquisition without repeated `PLL_NOT_STABLE` assertions, expected busy-flag clearing after divider updates, and successful eMMC operation at the intended rate after the PLL and its gates are enabled.
