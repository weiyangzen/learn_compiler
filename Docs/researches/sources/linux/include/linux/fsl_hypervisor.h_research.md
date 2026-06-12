# Research: sources/linux/include/linux/fsl_hypervisor.h

## Purpose
`fsl_hypervisor.h` bridges Freescale hypervisor UAPI definitions and kernel failover notification registration.

## Important APIs/Data Structures
The kernel-facing APIs are `fsl_hv_failover_register(struct notifier_block *nb)` and `fsl_hv_failover_unregister(struct notifier_block *nb)`. The rest of the ioctl ABI is included from `uapi/linux/fsl_hypervisor.h`.

## Control Flow
Drivers allocate and initialize a notifier block, register for hypervisor failover events, receive callbacks via the notifier chain, and unregister with the same block during teardown.

## Dependencies
It includes the UAPI hypervisor header and references `struct notifier_block`.

## Integration Points
Freescale hypervisor management driver, kernel drivers that must react to partition failover, and userspace ioctl consumers share this header.

## Risks
Notifier registration must be balanced. Callback priority and lifetime of the notifier block matter because failover events can arrive asynchronously.

## Test/Build Signals
Builds of hypervisor-aware drivers, notifier registration/unregistration, simulated failover events, and UAPI ioctl compatibility are the relevant signals.
