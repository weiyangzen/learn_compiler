# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptvf_main.c

## Purpose
Implements the OcteonTX CPT Virtual Function PCI driver. It performs VF probe/remove, allocates command and pending queues, configures queue registers, manages MSI-X interrupts and tasklets, negotiates with the PF over mailbox messages, registers crypto algorithms, and exposes a small sysfs control surface.

## Important APIs/Data Structures
- `otx_cptvf_probe()` and `otx_cptvf_remove()` are the PCI lifecycle hooks.
- Queue/resource helpers include `alloc_command_queues()`, `alloc_pending_queues()`, `init_worker_threads()`, and the matching cleanup functions.
- Interrupt paths are `cptvf_misc_intr_handler()` and `cptvf_done_intr_handler()`.
- `cptvf_device_init()` programs queue base address, doorbell state, coalescing, and enable bits.
- Sysfs interfaces are `vf_type`, `vf_engine_group`, `vf_coalesc_time_wait`, and `vf_coalesc_num_wait`.

## Control Flow
- Probe enables PCI, maps BAR0, allocates MSI-X vectors, requests the misc interrupt, and enables mailbox/software-error interrupts.
- It synchronously checks PF readiness via mailbox, initializes software queues and tasklets, informs the PF about queue length, programs VF queue registers, requests group and priority assignment, and then registers the DONE interrupt.
- After IRQ affinity is set, it sends `VF_UP`, registers crypto algorithms through `otx_cpt_crypto_init()`, and creates sysfs entries.
- Done interrupts acknowledge completion count and schedule the tasklet, while misc interrupts dispatch mailbox or error handling.
- Remove sends `VF_DOWN` to the PF and then tears down sysfs, crypto algorithms, IRQs, queue state, BARs, and PCI resources.

## Dependencies
- Uses mailbox helpers from `otx_cptvf_mbox.c`, request completion from `otx_cptvf_reqmgr.c`, and crypto registration from `otx_cptvf_algs.c`.
- Depends heavily on register unions from `otx_cpt_hw_types.h` through included headers.

## Integration Points
- Integrates the VF with the kernel PCI, IRQ, tasklet, and sysfs subsystems.
- Supplies the ready device and queue environment that the request manager and algorithm layer require.
- Coordinates directly with the PF mailbox implementation for bring-up and queue binding.

## Risks
- Error unwinding is long and ordered; future changes can easily miss one of the many allocated resources.
- The VF only becomes usable after several synchronous mailbox transactions, making PF responsiveness a hard dependency in probe.
- Queue allocation assumes a single queue but still keeps generalized data structures, so partial multi-queue evolution could leave mismatched assumptions.

## Test/Build Signals
- Build signal: links into the VF composite object.
- Runtime signals include successful probe, stable mailbox negotiation, working DONE interrupts under load, sysfs reads/writes succeeding, and clean removal after active traffic.
