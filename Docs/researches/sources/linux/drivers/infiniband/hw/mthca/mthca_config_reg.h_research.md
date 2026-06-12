# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_config_reg.h

## Purpose
This header centralizes PCI BAR register offsets and sizes for mthca command, event, interrupt-clear, and EQ consumer-index register mappings.

## Important APIs/Data Structures
- `MTHCA_HCR_BASE` / `MTHCA_HCR_SIZE` identify the host command register window.
- `MTHCA_ECR_BASE`, `MTHCA_ECR_SIZE`, `MTHCA_ECR_CLR_BASE`, and `MTHCA_ECR_CLR_SIZE` describe Tavor event cause registers and clear registers.
- `MTHCA_MAP_ECR_SIZE` combines ECR and clear ranges.
- `MTHCA_CLR_INT_BASE` / `MTHCA_CLR_INT_SIZE` define interrupt clear registers.
- `MTHCA_EQ_SET_CI_SIZE` describes the Arbel EQ set-consumer-index MMIO range.

## Control Flow
There is no runtime control flow. The constants parameterize ioremap and MMIO operations elsewhere.

## Dependencies
- No included headers beyond include guards.
- Assumes mthca PCI BAR layout and firmware-reported register bases used by command and EQ code.

## Integration Points
- `mthca_cmd.c` maps the HCR using these constants.
- `mthca_eq.c` maps ECR, clear-int, EQ-arm, and EQ-set-CI windows using these definitions.
- `mthca_main.c` includes this header as part of device bring-up context.

## Risks
- Incorrect offsets lead to MMIO writes hitting the wrong device registers.
- Tavor and memfree hardware use different EQ register paths, so shared constants must be applied only in the appropriate mode.

## Test/Build Signals
- Build-time signal is simple inclusion.
- Runtime signal is successful firmware command posting and interrupt/EQ acknowledgement without MMIO faults or lost interrupts.
