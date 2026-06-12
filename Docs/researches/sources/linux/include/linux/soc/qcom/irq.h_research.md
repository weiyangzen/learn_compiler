# Research: sources/linux/include/linux/soc/qcom/irq.h

## Purpose
Defines Qualcomm-specific IRQ-domain wakeup flags and a helper to identify PDC-managed wakeup handling.

## Important APIs/Data Structures
`GPIO_NO_WAKE_IRQ` is a sentinel for absent wake IRQs. `IRQ_DOMAIN_FLAG_QCOM_PDC_WAKEUP` and `IRQ_DOMAIN_FLAG_QCOM_MPM_WAKEUP` extend non-core IRQ-domain flags. `irq_domain_qcom_handle_wakeup()` tests for PDC wakeup handling.

## Control Flow
Interrupt-controller code sets domain flags. GPIO or wakeup setup paths call the helper and decide whether masking/configuration is handled by TLMM, PDC, or MPM.

## Dependencies
Depends on `<linux/irqdomain.h>` and the generic IRQ-domain flag namespace.

## Integration Points
Qualcomm GPIO, PDC, MPM, and wakeup interrupt controllers use these flags to coordinate wake-capable IRQ routing.

## Risks
Wrong flag assignment can mask at the wrong controller or fail wake configuration. The helper checks only the PDC flag, so MPM handling remains explicit in consumers.

## Test/Build Signals
Build signals are Qualcomm irqchip/GPIO users compiling. Runtime signals include wakeup IRQs firing from suspend and no spurious masking on non-PDC domains.
