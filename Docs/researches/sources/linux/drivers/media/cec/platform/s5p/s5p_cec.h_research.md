# Research: sources/linux/drivers/media/cec/platform/s5p/s5p_cec.h

## Purpose
This header defines shared Samsung S5P CEC driver state, status bits, buffer sizes, and simple state-machine values.

## Important APIs/Data Structures
The main structure is `struct s5p_cec_dev`, containing device pointer, IRQ, clock, PMU regmap, MMIO base, CEC adapter/notifier, current message, and TX/RX state. It defines TX/RX status masks such as `CEC_STATUS_TX_DONE`, `CEC_STATUS_TX_NACK`, `CEC_STATUS_RX_DONE`, and `CEC_STATUS_RX_ERROR`, plus 16-byte TX/RX buffer sizes.

## Control Flow
The header has no executable flow. It establishes the state fields used by `s5p_cec.c` IRQ handling and adapter callbacks and by `exynos_hdmi_cecctrl.c` helper implementations.

## Dependencies
It forward-declares CEC notifier and uses kernel/media types through including C files. It assumes the CEC maximum message size aligns with the declared 16-byte hardware buffers.

## Integration Points
Both S5P CEC C files include this header, making it the private contract between framework logic and MMIO helper logic.

## Risks
Status bit definitions must match the hardware status word used by `s5p_cec_get_status`. Incorrect buffer sizes or state values can cause truncation, invalid completion reporting, or silent RX drops.

## Test/Build Signals
Compilation of both S5P objects validates type availability. Runtime validation is visible through correct status classification and matching RX length extraction from the status high byte.
