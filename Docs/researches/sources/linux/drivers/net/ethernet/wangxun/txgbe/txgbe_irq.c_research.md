# Research: sources/linux/drivers/net/ethernet/wangxun/txgbe/txgbe_irq.c

## Purpose
`txgbe_irq.c` implements TXGBE interrupt enablement, queue MSI-X requests, misc interrupt domain setup, nested link/GPIO IRQ dispatch, PTP event handling, and VF mailbox interrupt integration.

## important APIs/data structures
Public APIs are `txgbe_irq_enable()`, `txgbe_request_queue_irqs()`, `txgbe_free_misc_irq()`, and `txgbe_setup_misc_irq()`. Important structures include `struct txgbe`, `struct wx`, `struct irq_domain`, `struct irq_chip`, `struct wx_q_vector`, and MSI-X entries.

## control flow
Open calls `txgbe_setup_misc_irq()` to create an IRQ domain, map link/GPIO sub-IRQs, request the parent threaded IRQ, then request nested link and optional GPIO IRQs. Queue MSI-X IRQs are requested separately for each active q_vector. The top-level misc handler reads cause state, handles VF mailbox immediately for MSI-X, schedules NAPI for legacy/MSI queue causes, stores `eicr`, and wakes the thread. The thread dispatches nested link/GPIO interrupts, checks PTP PPS events, and reenables misc interrupts.

## Dependencies
Dependencies include Linux IRQ domain and PCI APIs, shared `wx_type.h`, `wx_lib.h`, `wx_ptp.h`, `wx_hw.h`, `wx_sriov.h`, and local `txgbe_type.h`, `txgbe_phy.h`, `txgbe_irq.h`, `txgbe_aml.h`.

## integration points
`txgbe_main.c` uses these functions in open/close/up paths. Link IRQ handling integrates with PHY code, GPIO IRQ handling with AML module detection, SR-IOV with `wx_msg_task()`, and PTP with `wx_ptp_check_pps_event()`.

## Risks
IRQ setup has multiple unwind points and must dispose domain mappings correctly. MSI-X and legacy/MSI paths share state but handle queue causes differently. GPIO nested IRQ is skipped for SP MACs, so callers must match free/setup symmetry. VF mailbox handling reenables misc interrupts in the hard handler for MSI-X, which is timing-sensitive.

## test/build signals
Runtime validation includes successful open with MSI-X and fallback MSI/legacy modes, NAPI polling under traffic, link IRQ events, AML GPIO module events, PTP PPS events, VF mailbox messages, and clean close/remove without IRQ leaks.
