# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_isr.c

## Purpose
Handles IRQ vector allocation, MSI-X setup, AE/bundle ISR registration, VF-to-PF interrupt routing, tasklet scheduling for bank responses, and a shared miscellaneous workqueue.

## Important APIs/Data Structures
Exports ISR resource alloc/free helpers, VF2PF interrupt enable/disable helpers on PF builds, and misc workqueue init/queue/flush functions.

## Control Flow
MSI-X vectors are sized based on bank count and SR-IOV mode. Bank vectors schedule `resp_handler` tasklets after clearing interrupt flags. The AE vector handles VF2PF interrupts, then PM interrupts, then RAS interrupts. Resource allocation sequences vector-table allocation, PCI vector enablement, tasklet setup, and `request_irq`; teardown reverses that ordering. A per-CPU reclaim workqueue backs deferred misc tasks used by other subsystems.

## Dependencies
Uses PCI/MSI-X APIs, tasklets, PFVF ops, transport bank structures, RAS/PM callbacks, and workqueue infrastructure.

## Integration Points
Called from `adf_init.c` through hardware callback slots; SR-IOV work dispatch and telemetry/timer delayed work both depend on the misc workqueue helpers defined here.

## Risks
IRQ affinity, SR-IOV mode switches, and deferred tasklets are all concurrency-heavy. Allocation or partial-request failures must unwind cleanly or interrupt state will leak. Spurious or malicious VF interrupt floods are only partially mitigated with rate limiting.

## Test/Build Signals
Successful MSI-X allocation/request, visible bank/AE IRQ naming, and stable VF interrupt handling are key runtime signals.
